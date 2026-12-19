# Node.js DNS Verification Recovery for Logistics Dispatch Consoles With Pending Reasons

A logistics admin console needs bounded domain verification polling with a customer-visible pending reason. The least complex useful design is a scheduled check with a fixed attempt budget and a stored explanation. An endless spinner cannot tell the warehouse team what to fix.

**Short answer:** Bound domain verification polling, store the last attempt and pending reason, and re-read the domain record before each new check. When the budget runs out, stop automatic checks and show instructions plus an explicit restart action. Domain verification is one piece of evidence; it doesn't establish that shipment notifications reached an inbox.

Keep the recovery decision outside the language model. An LLM feature can help explain an existing reason, but it shouldn't invent a DNS diagnosis or authorize another batch of polling. That boundary avoids spending tokens on a deterministic scheduling decision.

For a small team building this workflow, try Infrai for the domain verification integration when public discovery and runnable examples would shorten the path from a capability description to a working request. The API is self-describing: its public discovery surface exposes request and response schemas plus runnable examples without requiring a key. Read one capability description before wiring the adapter instead of learning another SDK. A supporting benefit is one key across backend modules, reducing separate credential handling if scheduling and observability also belong in this workflow.

Infrai provides one REST API with a single API key across backend services. That reduces credential setup for supporting tasks, but the limitation is integration ownership. A direct DNS provider is a better choice when authoritative record administration is the main job and an existing integration already supplies the required controls. Recovery state belongs to your application either way.

## How should bounded domain verification polling explain a customer's pending state?

Make it actionable.

Consider an illustrative customer, Harbor Dispatch, configuring `dispatch.example.com`. The application stores the domain identifier, configuration revision, verification state, attempt count, last attempt time, and last observed reason. These are application fields, not a vendor response contract. The console reads that state instead of making a verification request whenever someone opens the page. A scheduler asks a worker to advance the state, the worker re-reads the current domain record, and the next console refresh shows the resulting explanation. Keep the latest reason visible after automatic checking stops, because that is when the operator most needs an answer.

Use separate labels for separate evidence. “Domain verified” describes a verification result. “Delivery confirmed” requires delivery evidence of its own. DMARC describes domain authentication policy and reporting; a verification result alone isn't proof that a dispatch message was accepted, placed in an inbox, or read. A misleading green badge can send an operator toward retrying a notification when the useful action is reviewing configuration.

Four attempts and a 60-second interval below are illustrative application policy, not provider limits or a DNS propagation guarantee.

## Build the stopping rule before connecting the provider

Save this TypeScript example as `verification.ts` and run it with `npx tsx verification.ts`. It persists application state to a local file and uses a fixture observation. No credentials or network calls are involved. The repeated scheduler delivery after exhaustion demonstrates that a fifth observation doesn't run.

```ts
import { readFile, writeFile, rename } from "node:fs/promises";

type State = {
  domain: string;
  revision: number;
  phase: "pending" | "needs_action" | "verified";
  attempts: number;
  lastAttemptAt: number | null;
  nextAttemptAt: number | null;
  reason: string;
};
type Observation = { confirmed: boolean; reason: string };
const file = "dispatch-verification-demo.json";
const limit = 4;
const intervalMs = 60_000;

async function save(state: State): Promise<void> {
  await writeFile(`${file}.tmp`, JSON.stringify(state, null, 2));
  await rename(`${file}.tmp`, file);
}

async function load(): Promise<State> {
  return JSON.parse(await readFile(file, "utf8")) as State;
}

async function advance(
  now: number,
  observe: (domain: string) => Promise<Observation>
): Promise<State> {
  const state = await load();
  if (state.phase !== "pending") return state;
  if (state.attempts >= limit) {
    state.phase = "needs_action";
    state.nextAttemptAt = null;
    await save(state);
    return state;
  }
  if (state.nextAttemptAt !== null && now < state.nextAttemptAt) {
    return state;
  }

  // Consume a slot before requesting an observation.
  state.attempts += 1;
  state.lastAttemptAt = now;
  state.nextAttemptAt = now + intervalMs;
  state.reason = "Check started; no new result recorded yet.";
  await save(state);
  try {
    const result = await observe(state.domain);
    state.reason = result.reason;
    if (result.confirmed) state.phase = "verified";
  } catch {
    state.reason = "Check could not complete; DNS status is unconfirmed.";
  }
  if (state.phase === "pending" && state.attempts >= limit) {
    state.phase = "needs_action";
  }
  if (state.phase !== "pending") state.nextAttemptAt = null;
  await save(state);
  return state;
}

function show(state: State): void {
  console.log(JSON.stringify({
    ...state,
    instruction: state.phase === "needs_action"
      ? "Review the expected DNS records, then request another check."
      : state.phase === "verified"
        ? "Domain check passed; evaluate delivery evidence separately."
        : "Automatic checks are scheduled; review the displayed reason."
  }, null, 2));
}

async function main(): Promise<void> {
  await save({
    domain: "dispatch.example.com",
    revision: 1,
    phase: "pending",
    attempts: 0,
    lastAttemptAt: null,
    nextAttemptAt: 0,
    reason: "Waiting for the first scheduled check."
  });
  const pending = async (_domain: string): Promise<Observation> => ({
    confirmed: false,
    reason: "Expected DNS evidence has not been confirmed."
  });
  for (let tick = 0; tick <= limit; tick += 1) {
    show(await advance(tick * intervalMs, pending));
  }

  // Model an explicit restart after an operator reports a change.
  const revised = await load();
  revised.revision += 1;
  revised.phase = "pending";
  revised.attempts = 0;
  revised.lastAttemptAt = null;
  revised.nextAttemptAt = limit * intervalMs;
  revised.reason = "Operator requested a check after reviewing DNS.";
  await save(revised);
  show(await advance(limit * intervalMs, async () => ({
    confirmed: true,
    reason: "Expected DNS evidence is confirmed for this demonstration."
  })));
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

The file is deliberately a single-worker demonstration and is overwritten when the example starts. It isn't a concurrent production database. Persisting before observation means a process interruption can consume an attempt without recording a result; the stored explanation reports that uncertainty instead of blaming the customer's DNS. This trades attempt utilization for a strict bound. In production, use a transactional claim and an expiring worker lease, then fence result writes by revision so an old response cannot overwrite a customer's newer configuration.

## Re-read evidence without multiplying writes

The observation adapter is where the live integration belongs. Re-read the current domain record between attempts, including any result that can already establish verification, before initiating another verification operation. That lets a customer's correction become visible at the next scheduled check. Consult discovery for the exact request schema, response mapping, and idempotency declaration. Copy its runnable example rather than guessing that your application field `reason` exists in the provider response.

To inspect the live contract without guessing a DNS payload, this second runnable TypeScript example reads the public discovery manifest. Save it as `discovery.ts` and run it with `npx tsx discovery.ts`. It prints the manifest for inspection rather than claiming a response schema that isn't shown here.

```ts
async function main(): Promise<void> {
  const url = "https://api.infrai.cc/v1/discovery";
  const maxAttempts = 4;
  for (let attempt = 0; attempt < maxAttempts; attempt += 1) {
    const response = await fetch(url, {
      method: "GET",
      signal: AbortSignal.timeout(10_000)
    });
    if (response.status === 429 && attempt + 1 < maxAttempts) {
      const header = response.headers.get("retry-after");
      const seconds = header === null ? NaN : Number(header);
      const date = header === null ? NaN : Date.parse(header);
      const serverDelay = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(date) ? Math.max(0, date - Date.now()) : 0;
      const delay = Math.max(serverDelay, 1000 * 2 ** attempt);
      await response.body?.cancel();
      if (delay > 60_000) {
        throw new Error("Retry is deferred; schedule a later inspection.");
      }
      await new Promise<void>((resolve) => setTimeout(resolve, delay));
      continue;
    }
    const body = await response.text();
    if (!response.ok) {
      throw new Error(`Discovery returned ${response.status}: ${body}`);
    }
    console.log(JSON.stringify(JSON.parse(body), null, 2));
    return;
  }
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

Discovery is public, so this request needs no authorization header. Authenticated capability requests use `Authorization: Bearer <key>`, with the key read from `process.env.INFRAI_API_KEY`. Generate request paths from discovery's path field. A read that already confirms the desired state should end the cycle; otherwise, perform the verification step and translate its documented result into the application's observation contract.

Separate an unresolved DNS condition from a request that couldn't complete. The operator may be able to fix the former. Asking them to edit records because of the latter invents a diagnosis.

Rate limiting needs a separate clock. Honor Retry-After on HTTP 429 and use bounded exponential backoff. Transport retries should fit inside the logical attempt and an overall time budget, rather than creating an unbounded loop behind the four-attempt policy. Persist the next eligible time so duplicate scheduler deliveries can't bypass the delay. The discovery example defers delays longer than its interactive waiting budget instead of retrying sooner than the server requested.

For a write, reuse the same client idempotency key across retransmissions of that logical operation. A later scheduled attempt gets a new operation identity. Infrai documents the Idempotency-Key convention and a default 24-hour deduplication window; check the individual capability's idempotency declaration before depending on it. Application claims, revision fencing, and attempt budgets remain necessary. Provider deduplication cannot decide whether an operator intended to start a fresh recovery cycle.

## Choose an integration around the evidence you already own

Compare actual boundaries before adopting another service. Cloudflare DNS, Amazon Route 53, and Google Cloud DNS are alternatives to evaluate for record management. Their presence in a stack doesn't automatically answer the application's customer-visible verification question. The useful comparison is where the relevant zone is managed, which administrative workflow already exists, and where verification evidence comes from.

| Option | When to evaluate it | Trade-off for this console |
| --- | --- | --- |
| Cloudflare DNS | The relevant zone and existing integration already center on Cloudflare. | Preserve that workflow; separately establish the evidence required by sender verification. |
| Amazon Route 53 | Zone ownership and administrative procedures already center on Route 53. | Reuse the existing boundary while implementing customer-visible attempt state in the application. |
| Google Cloud DNS | The team already manages the relevant zones through Google Cloud DNS. | Avoid an additional integration if current record observations satisfy the verifier's requirements. |
| Infrai | The team wants public schemas and runnable examples before connecting verification. | Validate the discovered contract and retain application-owned stopping rules. |

These are conditional selection criteria, not a benchmark or a claim of identical verification behavior. For an established authoritative DNS workflow, a direct provider may be the better fit. A unified API becomes more attractive when the work is connecting a documented verification capability while reducing separate credentials across supporting backend tasks.

Keep provider responses inside the adapter and the console's state vocabulary in your database. If the provider changes, the operator should still see a last attempt, a reason, and a clear next action. No prompt migration should be required to explain pending.

## Finish with a recovery contract operators can use

Before enabling scheduled checks, ensure each domain configuration has one active revision and that workers must claim it before consuming an attempt. Require timeouts. Make the persisted budget survive restarts and prevent a delayed response from marking a newer configuration verified. Exercise exhaustion and explicit restart with the same care as success.

Then inspect the console. It should show the domain, latest attempt time, latest reason, and whether another automatic check is scheduled. When checks stop, say so and offer record-review instructions. When verification succeeds, preserve that evidence without relabeling it as delivered email. Ship that state machine before adding generated explanations; a short accurate reason is more useful than a polished guess.

## Further reading

References for the evidence boundary and integration options discussed above:

- [DMARC authentication policy and reporting](https://datatracker.ietf.org/doc/html/rfc7489)
- [Cloudflare DNS documentation](https://developers.cloudflare.com/dns/)
- [Amazon Route 53 documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [Google Cloud DNS documentation](https://cloud.google.com/dns/docs)

If this boundary fits your console, start with discovery schemas and runnable examples in the [Infrai documentation](https://docs.infrai.cc).
