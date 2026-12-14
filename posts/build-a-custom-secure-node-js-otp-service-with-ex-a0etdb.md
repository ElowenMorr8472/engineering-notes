# Build a Custom Secure Node.js OTP Service with External SMS Validation

Short answer: keep OTP generation and validation in your Node.js service, and treat the SMS provider as a delivery adapter. For an e-commerce compliance notice, persist a hashed code, expiry, attempt count, and provider message ID before sending. That gives you an auditable record when a carrier response arrives late or a user retries.

## How do you build a custom secure Node.js OTP service?

A compliance notice is a delivery claim, not merely a successful `send()` call. Store a salted hash of the OTP rather than the OTP itself. Keep the raw phone number out of ordinary logs, redact it in dashboards, and attach a request ID to every state transition. The durable key is your own challenge ID; provider IDs are evidence attached to it.

For this flow, the state machine is `issued`, `submitted`, `delivered`, `verified`, `expired`, or `locked`. Verification remains a decision made by your service.

## A minimal Node.js path

The service uses Node.js `crypto` for randomness and one SMS OTP route. Write the challenge before the external call, then record the returned message ID. Replace the map with a database table in production.

```ts
import { createHash, randomInt, randomUUID, timingSafeEqual } from "node:crypto";

const rows = new Map<string, { hash: Buffer; expiresAt: number; attempts: number }>();
const endpoint = process.env.SMS_OTP_ENDPOINT;
const key = process.env.INFRAI_API_KEY;
if (!endpoint || !key) throw new Error("SMS_OTP_ENDPOINT and INFRAI_API_KEY are required");
const hash = (s: string) => createHash("sha256").update(s).digest();

export async function issueOtp(phone: string) {
  const code = randomInt(0, 1_000_000).toString().padStart(6, "0");
  const id = randomUUID();
  rows.set(id, { hash: hash(code), expiresAt: Date.now() + 300_000, attempts: 0 });
  const response = await fetch(endpoint, {
    method: "POST",
    headers: { Authorization: `Bearer ${key}`, "Content-Type": "application/json" },
    body: JSON.stringify({ phone, code, challenge_id: id })
  });
  if (response.status === 429) throw new Error("Rate limited; retry from a queue");
  if (!response.ok) throw new Error(`SMS error ${response.status}: ${await response.text()}`);
  return { challengeId: id, provider: await response.json() };
}

export function verifyOtp(id: string, candidate: string) {
  const row = rows.get(id);
  if (!row || Date.now() > row.expiresAt || row.attempts >= 5 || !/^\d{6}$/.test(candidate)) return false;
  row.attempts++;
  const actual = hash(candidate);
  const valid = timingSafeEqual(actual, row.hash);
  if (valid) rows.delete(id);
  return valid;
}
```

Retry a 429 with exponential backoff and honor `Retry-After`; use an idempotency key derived from `challengeId` so a timeout cannot create a second notice. Record `submitted` before queueing and keep provider status separate from verification.

## Which delivery adapter fits the boundary?

Twilio Verify is a managed verification product, so it owns more of the challenge lifecycle. Vonage Verify follows a similar hosted-flow model. Amazon SNS is lower level: you retain OTP policy and persistence while AWS controls become part of operations. SendGrid is primarily an email delivery option, useful for a fallback notice but not a substitute for an SMS verifier. A plain REST capability behind one key, such as Infrai's SMS capability, fits when the adapter contract matters more than a provider-specific SDK; swapping the service behind it leaves your Node.js contract intact. Its request metadata can be copied into the audit row, but metadata is not proof that a handset received a message.

| Option | Interface | Best fit | Main limit |
| --- | --- | --- | --- |
| Twilio Verify | SDK and REST | Hosted verification lifecycle | Less control of evidence fields |
| Vonage Verify | REST | Regional verification operation | Hosted flow shapes your policy |
| Amazon SNS | SDK and REST | Low-level SMS in AWS | You own OTP and audit logic |
| SendGrid | SDK and REST | Email fallback notices | Not an SMS OTP verifier |

The trade-off is ownership. Your service must enforce attempt limits, replay resistance, phone normalization, fraud throttles, and retention. SMS geographic fences and per-country spend circuit breakers stay in the business layer. These namespaces have no webhook events, so live delivery trails need pull status calls or a poller.

## Is the audit trail complete at verification time?

No. Verification proves that someone presented the code before expiry; it does not prove delivery, identity, or consent. Join issuance, provider submission/status, and verification by `challengeId`. Keep UTC timestamps and rejection reasons such as `expired`, `locked`, `mismatch`, or `provider_error`. Delete the code hash when the challenge closes, while retaining a separate access-controlled event record if policy requires it.

Choose a managed verifier when its hosted lifecycle is the requirement. Choose a custom Node.js service when your evidence schema and expiry controls are the requirement.

The implementation details become important at the edges. Normalize phone numbers to one canonical representation before hashing or sending, and reject destinations that your business rules do not serve. Rate-limit by account, device, IP range, and destination; a per-account limit alone lets an attacker rotate identities. Keep the challenge response deliberately vague so an attacker cannot learn whether a phone number is registered.\n\nA queue gives the SMS adapter room to retry without holding a login request open. Standard queues are at least once, so the worker must treat `challengeId` as idempotent and check the audit row before sending again. Expire queued work when the challenge expires. If you poll delivery status, record the poll time and the provider status verbatim, then map it to your own small state machine.\n\nFor incident review, make the audit row append-only and grant support staff access through a narrow, time-limited role. Hashing the code protects the database, but it does not protect a leaked phone number or a careless log line. Redaction belongs at ingestion, not only in the dashboard.\n\nThis design also leaves a clean migration path. A future provider adapter can implement the same `issueOtp` contract while the issuance, verification, and evidence tables stay unchanged. Run contract tests against a fake adapter and replay recorded provider responses, including malformed bodies and delayed statuses. That test boundary is more valuable than a second SDK in the application process.

## Further reading

- [RFC 4226: HOTP](https://www.rfc-editor.org/rfc/rfc4226)
- [Twilio Verify documentation](https://www.twilio.com/docs/verify)
- [Vonage Verify documentation](https://developer.vonage.com/en/verify/overview)
- [Amazon SNS SMS messaging](https://docs.aws.amazon.com/sns/latest/dg/sms_publish-to-phone.html)
- [RFC 7208: Sender Policy Framework](https://datatracker.ietf.org/doc/html/rfc7208)
