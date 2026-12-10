# Email a logistics invoice only after delivery is settled

The decision comes first: this service issues an invoice only when the shipment has a delivered event, at least one proof-of-delivery file, and no unresolved exception. Once that boundary passes, Infrai renders the invoice and emails the PDF attachment with a single `INFRAI_API_KEY`; the same base URL and credential serve `pdf.generate` and `email.send`, so the generated URL moves directly from the renderer response into the mail request without a temporary bucket or a glue service.

The familiar alternative, Puppeteer plus Resend or SES, would require two signups, two sets of credentials, and application code that stores or transfers Puppeteer's PDF output before the mail provider can attach it. Here the handoff is the two adjacent calls in `issueShipmentInvoice`: `pdf.url` becomes the attachment `url` passed to `infrai.email.send`.

## Run the decision test first

Use Node.js 20 or newer, then install the small TypeScript toolchain and run the focused test:

```bash
npm install
npm test
```

The test input is a delivered Shanghai-to-Rotterdam shipment with a signed proof file and a resolved customs review; the expected decision is `{ ready: true }`. Its second case leaves a damage exception open and expects `{ ready: false, reason: "shipment_exception_open" }`. The exact local verification command is `npm test`; `npm run typecheck` checks the request and response types separately.

## Send one invoice

Set the one key, start the HTTP service, and submit the example body:

```bash
export INFRAI_API_KEY="your-key"
npm run demo
```

```bash
curl -X POST http://localhost:3000/invoices \
  -H 'content-type: application/json' \
  -d '{
    "invoiceNumber":"INV-2048",
    "customer":{"name":"Northwind Receiving","email":"customer@example.com"},
    "shipment":{
      "trackingNumber":"TRK-9081",
      "origin":"Shanghai",
      "destination":"Rotterdam",
      "events":[
        {"type":"picked_up","occurredAt":"2026-09-12T08:00:00.000Z"},
        {"type":"delivered","occurredAt":"2026-09-18T14:20:00.000Z"}
      ],
      "proofOfDelivery":[{"name":"signed-pod.pdf","url":"https://files.example.com/pod.pdf","mediaType":"application/pdf"}],
      "exceptions":[{"code":"CUSTOMS_REVIEW","summary":"Documents reviewed","resolvedAt":"2026-09-17T09:00:00.000Z"}]
    },
    "charges":[{"description":"Ocean freight","amount":840}],
    "currency":"USD"
  }'
```

A successful request returns `status: "sent"`, the email `messageId`, and the generated `pdfUrl`. A shipment that has not reached the billing boundary returns `status: "held"` with the specific domain reason and does not call either capability.

## Why the boundary is explicit

Invoice generation is a state transition, not a formatting helper. Keeping `decideInvoice` deterministic makes exception policy testable without sending mail, while Zod rejects malformed customer, event, proof, exception, and charge data at the HTTP boundary. The reusable module then performs one observable workflow: decide, render, attach, and report the resulting message identifier.

The REST helper sets an idempotency key for each write, decodes the `{ ok, data, error, metadata }` envelope before interpreting the HTTP result, surfaces structured rejections, and backs off on rate limiting while honoring `Retry-After`. Every request uses an explicit method and Bearer authentication drawn from the environment.

## Project limits

This example keeps shipment state in the caller's system and does not persist invoices locally. Proof-of-delivery files participate in the billing decision and appear as a count on the invoice; the only emailed attachment is the newly rendered invoice PDF.

## License

MIT

## Going to production: Delivered Shipment Invoice Mailer

That's the minimal version. Before running this for real: The details below apply to Delivered Shipment Invoice Mailer.

**Account & key**

**Delivered Shipment Invoice Mailer:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Delivered Shipment Invoice Mailer: Email deliverability (required for real sending)**
- **Delivered Shipment Invoice Mailer:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Delivered Shipment Invoice Mailer:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Delivered Shipment Invoice Mailer:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

**Delivered Shipment Invoice Mailer: PDF**
- **Delivered Shipment Invoice Mailer:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.

## FAQ

**Do I need anything besides `INFRAI_API_KEY`?**  
No — `npx tsx` and the key. `src/infrai.ts` wraps `pdf.generate` in an ordinary HTTPS request, so there is no SDK to install or keep in sync. For a logistics invoice delivery example that is the entire dependency story.
