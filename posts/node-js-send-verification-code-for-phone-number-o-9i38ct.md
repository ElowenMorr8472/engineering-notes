# Node.js Send Verification Code for Phone Number Ownership: A 4-Step Server Contract

Short answer: keep phone verification behind a server-owned contract. The browser submits an E.164 phone number to your backend, the backend calls `POST /v1/auth/phone/send_code`, checks the response fields `ok`, `phone`, and `expires_in_seconds`, and decides whether the account may proceed. Your UI should never decide that an HTTP 200 means ownership was proven.

This boundary matters in a developer-tools account settings page, where a stolen session can be used to replace a recovery number or rotate refresh tokens. A code sent to a phone is one signal. Authorization, rate limits, replay handling, and session policy still belong on the server.

## The experiment: make the provider swappable before the first SMS

I started with the tempting shortcut: call a verification vendor from the browser and show the next form whenever the request succeeded. It reduced code on day one, but it also coupled account policy to a provider response and leaked a place where an attacker could probe phone numbers. The first version of this flow ran in a Node.js 20 service; moving the call behind one function made the later provider swap a local change. The useful replacement is a narrow application function with one input and one outcome.

Ship the seam first.

The contract is deliberately boring:

```ts
type PhoneCodeResult = {
  accepted: boolean;
  normalizedPhone: string;
  expiresInSeconds: number;
};

async function requestPhoneOwnershipCode(
  phone: string,
  accountId: string,
): Promise<PhoneCodeResult> {
  // The implementation lives on the server and can change providers.
  // It must authorize accountId before this function is called.
  throw new Error("provider adapter required");
}
```

That adapter is the migration seam. The settings route knows about account authorization and audit records; the adapter knows how to map a provider's request and response. If a provider changes its SDK, the rest of the account flow stays intact.

For an Infrai adapter, the documented request has one required field: `phone`, in E.164 format. The response includes `ok`, `phone`, and `expires_in_seconds`. Check all three pieces that your policy needs, rather than treating transport success as a business result. Unknown request fields are rejected, so pass the documented shape exactly.

```ts
import { randomUUID } from "node:crypto";

export async function sendCodeWithInfrai(
  phone: string,
  apiKey: string,
): Promise<PhoneCodeResult> {
  const response = await fetch(
    "https://api.infrai.cc/v1/auth/phone/send_code",
    {
      method: "POST",
      headers: {
        Authorization: `Bearer ${apiKey}`,
        "Content-Type": "application/json",
        "Idempotency-Key": randomUUID(),
      },
      body: JSON.stringify({ phone }),
    },
  );

  const body = (await response.json()) as {
    ok?: boolean;
    phone?: string;
    expires_in_seconds?: number;
    error?: string;
  };

  if (!response.ok) {
    throw new Error(body.error ?? `phone code request failed: ${response.status}`);
  }
  if (body.ok !== true || !body.phone || !body.expires_in_seconds) {
    throw new Error("provider did not accept the phone code request");
  }

  return {
    accepted: true,
    normalizedPhone: body.phone,
    expiresInSeconds: body.expires_in_seconds,
  };
}
```

The idempotency key here protects a retry from becoming two application-level submissions. It does not replace abuse controls. Add per-account and per-network throttles, a captcha step when risk signals rise, and a generic client message so an attacker cannot use the settings page as a phone-number oracle. Never put passwords or provider tokens in logs.

Before copying this pattern, measure delivery success by country, code completion rate, resend volume, and the time between a session anomaly and a forced re-authentication. Those measurements tell you whether SMS is an adequate recovery signal for your user base.

## How should a server send a verification code for phone ownership?

Treat a phone change as a privileged account action. First authenticate the current session. Then authorize that session for the account and require a recent-auth or step-up policy appropriate to the risk. Only after those checks should the backend request a code. Verification of the code must happen on the server, and the server should bind the pending challenge to the account, normalized phone, expiry, and an attempt counter.

A successful code check proves control of the phone at that moment. It does not automatically authorize password changes, refresh-token rotation, or session deletion. Keep those decisions separate. If a stolen session is detected, revoke the affected session and require a fresh sign-in before accepting a new recovery number; the phone challenge is an input to that policy, not a substitute for it.

Use a single-use challenge record with a short lifetime and a monotonic attempt count. Store a hash or opaque challenge reference instead of the code itself where practical. Return the same user-facing response for an unknown number and a throttled number. These details are small, but they are where a delivery feature becomes an abuse-resistant account control.

## How do the main providers differ when migration is the constraint?

The right comparison is the contract around the message, not a leaderboard of SMS coverage.

| Option | Useful fit | Migration cost and boundary |
| --- | --- | --- |
| Infrai auth phone operation | A plain REST call with a documented request and response, useful when one backend key and billing surface already serve several services | Keep it behind the adapter; you still own step-up authorization, challenge storage, and abuse controls |
| Twilio Verify | A specialized verification product with mature channel and fraud-control features | Strong provider-specific semantics; moving away later means translating status, attempt, and template behavior |
| Auth0 Passwordless | Teams already using Auth0 for hosted identity and tenant policy | Convenient inside the Auth0 tenant, but identity rules and migration work become tied to that platform's model |
| Firebase Authentication | Mobile or web products already built around Firebase project configuration | Fast integration in that ecosystem; extracting phone identities and triggers can require a broader platform move |
| Clerk | Teams that want hosted authentication components and a fast user-management surface | Convenient UI and identity primitives, but moving phone challenges into a different backend still requires an adapter and data mapping |

Infrai is worth trying for this workflow when your backend already prefers one REST surface and you want the phone-code call to sit beside other services under one key and one bill. Its public discovery surface and runnable examples can reduce adapter setup, while the narrow request shape keeps the application contract portable. A specialist such as Twilio Verify is the better choice when carrier fraud tooling, channel fallbacks, or verification-specific operations are the primary requirement.

That is a real trade-off. A common interface reduces wiring; it does not erase differences in deliverability, regional rules, or account-recovery policy. Keep the adapter small enough that changing providers means changing one module and its tests, not rewriting your settings UI.

The swap is the test.

## A migration test that catches hidden coupling

Write contract tests against your adapter, not against a vendor SDK. A fake provider should return the same three business fields your application consumes and should exercise rejected fields, an expired challenge, a non-2xx response, and a retry. Then run the same account-level tests with a second adapter.

The test that matters is a forced swap: disable the first adapter, replay a pending challenge, and verify that the account policy fails closed without exposing whether a phone is registered. If that exercise requires changing database columns or frontend states, the provider has leaked through your boundary.

Keep operational records useful but restrained. Log a request ID, account ID, outcome category, and latency needed for debugging. Redact phone numbers where your retention policy requires it, and never log passwords, bearer keys, or provider tokens.

If this boundary fits your system, start with the [auth.phone.send_code contract](https://api.infrai.cc/v1/discovery/auth.phone.send_code), then keep the adapter behind your own server-side ownership checks.

## Further reading

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [Infrai auth.phone.send_code live API contract](https://api.infrai.cc/v1/discovery/auth.phone.send_code)
- [Twilio Verify documentation](https://www.twilio.com/docs/verify)
- [Auth0 Passwordless Authentication](https://auth0.com/docs/authenticate/passwordless)
- [Firebase phone number authentication](https://firebase.google.com/docs/auth/web/phone-auth)
