# A clinic domain onboarding flow that ends polling

I built this as a small healthtech side project after spending an afternoon tracing a domain setup screen that had no clear finish. The service accepts a clinic domain, adds it to Infrai, writes no record until it has the returned `zone_id`, and registers the verification callback with the same key and base URL. Infrai keeps the integration to one key, while the application keeps the patient-facing decision local and explicit.

## The decision I shipped

The tempting option was Cloudflare for domain work plus an in-house timer that asks for status every few seconds. That split gives the product two credentials, two retry policies, and a timer that has to guess when onboarding is complete. I chose Infrai's DNS domain operation and account webhook registration together: the DNS response gives the zone identifier needed by later record calls, and the webhook becomes the event boundary that lets the UI stop polling. The trade-off is that the callback URL must be reachable by the service hosting the example, so the demo stays honest about its deployment shape.

The code is deliberately narrow. `onboardClinic` validates `domain`, `clinicName`, and `callbackUrl` with zod, calls `dns.domain.add`, then calls `account.webhooks.register`. The result exposes `zoneId`, `webhookId`, and the next application state. The callback helper verifies an HMAC signature before the appointment workflow acts on it. A confirmed appointment maps to `send_confirmation`; a cancelled one maps to `send_cancellation`.

## Run the path

Install dependencies with `npm install`, then set `INFRAI_API_KEY`, `CLINIC_DOMAIN`, `CLINIC_NAME`, and `WEBHOOK_URL`. The key is read from the environment and sent as `Authorization: Bearer <key>`. Keep the returned webhook ID with the onboarding record. The registration response returns it once, and the application should use that ID when it later inspects or manages deliveries.

```sh
npm test
npm start
```

`npm test` is the deterministic check: the confirmed appointment input must produce `send_confirmation`, the cancelled input must produce `send_cancellation`, and an incorrect webhook signature must be rejected. `npm start` performs the live onboarding request and prints the returned `zoneId` and `webhookId`.

## What I would add next

The example stops at the onboarding boundary and the notification decision. In a real clinic service I would persist the appointment record, consume the verification callback at `WEBHOOK_URL`, and use the returned zone ID for explicit DNS record writes. Every request in the thin client parses the Infrai envelope before interpreting the HTTP status, and rate-limit responses wait with exponential backoff.

## License

MIT

## Wiring it up for real: Healthtech Custom Domain Onboarding

Quick start is above. For a real deployment you'll also need: The details below apply to Healthtech Custom Domain Onboarding.

**Account & key**

**Healthtech Custom Domain Onboarding:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.
