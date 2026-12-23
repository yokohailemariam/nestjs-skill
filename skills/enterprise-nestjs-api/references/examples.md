# Golden examples

These show the required **shape**, not exact APIs. Adapt decorators, auth helpers, the ORM, the transaction pattern and the error format to the repository and installed versions. Examples use Express and Prisma; apply the same checks with other platforms and ORMs.

## 1. Global deny-by-default auth guard with explicit public routes

```ts
// common/auth/public.decorator.ts
import { SetMetadata } from "@nestjs/common";
export const IS_PUBLIC = "isPublic";
export const Public = () => SetMetadata(IS_PUBLIC, true);

// common/auth/auth.guard.ts
@Injectable()
export class AuthGuard implements CanActivate {
  constructor(private readonly reflector: Reflector, private readonly tokens: TokenVerifier) {}

  async canActivate(ctx: ExecutionContext): Promise<boolean> {
    const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC, [ctx.getHandler(), ctx.getClass()]);
    if (isPublic) return true;

    const req = ctx.switchToHttp().getRequest<Request & { principal?: Principal }>();
    const token = extractBearer(req.headers.authorization);
    if (!token) throw new UnauthorizedException();

    // Verifies signature, pinned algorithms, exp/nbf, iss and aud.
    req.principal = await this.tokens.verify(token); // { userId, tenantId, permissions }
    return true;
  }
}

// app.module.ts: provider form applies in tests and hybrid apps too
providers: [{ provide: APP_GUARD, useClass: AuthGuard }, { provide: APP_GUARD, useClass: PermissionsGuard }]
```

## 2. Thin controller, strict DTO, record-level authorization, idempotent transactional write

```ts
// invoices/interface/dto/pay-invoice.dto.ts
export class PayInvoiceDto {
  @IsUUID() operationKey!: string;           // generated once per user intent; reused on retry
  @IsInt() @Min(0) expectedVersion!: number; // optimistic locking
  // No tenantId, amount or status: those are server-owned.
}

// invoices/interface/invoices.controller.ts
@Controller({ path: "invoices", version: "1" })
export class InvoicesController {
  constructor(private readonly payInvoice: PayInvoiceService) {}

  @Post(":id/pay")
  @RequirePermissions("invoice:pay") // route-level check in PermissionsGuard
  @HttpCode(200)
  async pay(
    @Param("id", new ParseUUIDPipe()) id: string,
    @Body() dto: PayInvoiceDto,              // global ValidationPipe: whitelist + forbidNonWhitelisted + transform
    @CurrentPrincipal() principal: Principal,
  ): Promise<InvoiceResponse> {
    const invoice = await this.payInvoice.execute({ principal, invoiceId: id, ...dto });
    return toInvoiceResponse(invoice);
  }
}

// common/idempotency/idempotency.service.ts: shared by every consequential write
@Injectable()
export class IdempotencyService {
  // Runs `work` once per key and returns the affected resource's ID. A replay returns the original ID.
  async once(
    tx: Prisma.TransactionClient,
    op: { tenantId: string; key: string; request: object },
    work: () => Promise<string>,
  ): Promise<string> {
    const requestHash = hashRequest(op.request);
    const prior = await tx.operation.findUnique({
      where: { tenantId_key: { tenantId: op.tenantId, key: op.key } },
    });
    if (prior) {
      if (prior.requestHash !== requestHash) throw new IdempotencyKeyConflictError();
      return prior.resourceId;
    }

    const resourceId = await work();
    // Unique (tenantId, key): a concurrent duplicate fails and rolls back; its retry gets the replay.
    await tx.operation.create({ data: { tenantId: op.tenantId, key: op.key, requestHash, resourceId } });
    return resourceId;
  }
}

// invoices/application/pay-invoice.service.ts: only invoice rules live here
@Injectable()
export class PayInvoiceService {
  constructor(
    private readonly prisma: PrismaService,
    private readonly idempotency: IdempotencyService,
    private readonly outbox: OutboxWriter,
  ) {}

  async execute(cmd: { principal: Principal; invoiceId: string; operationKey: string; expectedVersion: number }) {
    const { principal, invoiceId, operationKey, expectedVersion } = cmd;
    const { tenantId } = principal;

    return this.prisma.$transaction(async (tx) => {
      // Tenant-scoped load: another tenant's ID behaves like a missing one.
      const invoice = await tx.invoice.findFirst({ where: { id: invoiceId, tenantId } });
      if (!invoice) throw new InvoiceNotFoundError();
      // Record-level policy, checked on replays too. It covers who may pay, not invoice status.
      if (!canPayInvoice(principal, invoice)) throw new ForbiddenActionError();

      const request = { action: "invoice.pay", invoiceId, expectedVersion };
      const paidId = await this.idempotency.once(tx, { tenantId, key: operationKey, request }, async () => {
        // Atomic conditional update: version check prevents lost updates and double payment.
        const updated = await tx.invoice.updateMany({
          where: { id: invoiceId, tenantId, version: expectedVersion, status: "open" },
          data: { status: "paid", paidAt: new Date(), version: { increment: 1 } },
        });
        if (updated.count === 0) throw new InvoiceVersionConflictError();

        // Side effects go to the outbox inside the same transaction; a relay publishes after commit.
        await this.outbox.add(tx, { type: "invoice.paid.v1", tenantId, invoiceId });
        return invoiceId;
      });

      return tx.invoice.findUniqueOrThrow({ where: { id: paidId } });
    });
  }
}
```

Domain errors (`InvoiceNotFoundError`, `ForbiddenActionError`, `InvoiceVersionConflictError`, `IdempotencyKeyConflictError`) are mapped to 404 / 404-or-403 / 409 / 409 by the global exception filter (example 4), as is the unique violation from a concurrent duplicate (409).

## 3. Response mapping: never return the entity

```ts
// invoices/interface/dto/invoice.response.ts
export class InvoiceResponse {
  @ApiProperty() id!: string;
  @ApiProperty() number!: string;
  @ApiProperty({ enum: ["draft", "open", "paid", "void"] }) status!: InvoiceStatus;
  @ApiProperty({ description: "Integer minor units" }) amountMinor!: number;
  @ApiProperty({ example: "ETB" }) currency!: string;
  @ApiProperty({ format: "date" }) dueDate!: string; // "YYYY-MM-DD"
  @ApiProperty() version!: number;
}

export function toInvoiceResponse(row: Invoice): InvoiceResponse {
  return {
    id: row.id,
    number: row.number,
    status: row.status,
    amountMinor: row.amountMinor,
    currency: row.currency,
    dueDate: formatCalendarDate(row.dueDate),
    version: row.version,
    // Deliberately omitted: tenantId, internal notes, customer tax ID,
    // payment provider references, audit and soft-delete fields.
  };
}
```

## 4. Global exception filter with a stable error shape

```ts
@Catch()
export class AppExceptionFilter implements ExceptionFilter {
  constructor(private readonly logger: PinoLogger, private readonly cls: ClsService) {}

  catch(exception: unknown, host: ArgumentsHost) {
    const res = host.switchToHttp().getResponse<Response>();
    const correlationId = this.cls.getId();
    const { status, code, message, errors } = mapError(exception);
    // mapError: domain errors → 4xx with stable codes; HttpException (incl. validation) → its status;
    // anything else → 500 "internal_error" with a generic message.

    if (status >= 500) this.logger.error({ err: exception, correlationId }, "unhandled error"); // logged once, here
    res.status(status).type("application/problem+json").json({
      type: `https://errors.example.com/${code}`, // use the repo's convention
      title: message,
      status,
      code,
      errors,          // field errors for validation only
      correlationId,   // never stack traces, SQL or upstream bodies
    });
  }
}
```

## 5. Webhook: raw-body signature, replay protection, async processing

```ts
// main.ts
const app = await NestFactory.create(AppModule, { rawBody: true });

// payments/interface/provider-webhook.controller.ts
@Controller("webhooks/provider")
export class ProviderWebhookController {
  constructor(private readonly verifier: ProviderSignatureVerifier, private readonly inbox: WebhookInbox) {}

  @Public() // the signature is the authentication for this route
  @Post()
  @HttpCode(200)
  async receive(@Req() req: RawBodyRequest<Request>, @Headers("provider-signature") signature?: string) {
    if (!req.rawBody || !signature) throw new BadRequestException();

    // Verifies HMAC over the exact raw bytes and rejects stale timestamps.
    const event = this.verifier.verifyAndParse(req.rawBody, signature); // throws on failure
    // Unique constraint on provider event ID: a duplicate is not stored twice.
    await this.inbox.saveOnce(event.id, event.type, event.payload);
    // Enqueue on duplicates too, so a redelivery recovers from a crash after the save. The job is idempotent.
    await this.inbox.enqueueProcessing(event.id);
    return { received: true };
  }
}
```

## 6. Idempotent job handler

```ts
@Processor("invoice-emails")
export class InvoicePaidEmailProcessor extends WorkerHost {
  constructor(private readonly repo: InvoiceRepository, private readonly mailer: Mailer, private readonly sent: SentLog) {}

  async process(job: Job<{ tenantId: string; invoiceId: string; eventId: string }>) {
    // Payload holds IDs only; re-read current state.
    const invoice = await this.repo.findById(job.data.tenantId, job.data.invoiceId);
    if (!invoice || invoice.status !== "paid") return; // state changed: nothing to do

    if (await this.sent.has(job.data.eventId)) return;
    // Record after sending, so a crash never loses the email. The provider's idempotency key covers a resend.
    await this.mailer.sendInvoicePaid(invoice, { idempotencyKey: job.data.eventId });
    await this.sent.record(job.data.eventId);
  }
}
// Registered with bounded attempts, exponential backoff and a monitored failed-job path.
```
