# Node.js Tutor Accounting: SaaS MVP Uptime, Health Metrics, and Logs Explained

An external uptime checker adds another component, but a self-hosted health endpoint cannot establish whether students can reach your tutor from outside its infrastructure. TL;DR: use an external service for public availability, then collect internal health metrics and logs to explain latency and attribute spending across the tutor's agent loop. For a small edtech SaaS MVP serving US or EU users, those are separate decisions with different evidence requirements.

A tutor can answer its health check while one lesson consumes several model calls. It can also record successful calls while the public application is unreachable. Neither signal settles the other question. Start with the student-facing availability check; add enough accounting to distinguish one completed tutoring turn from the attempts it required.

Count every attempt.

The useful question here is reconciliation: can the application explain how a completed turn became a collection of billable attempts, without mistaking duplicate telemetry for additional work? That matters before a dashboard does. A latency chart can look reassuring while retries quietly change the amount of work behind each answer.

## Should SaaS uptime rely on a self-hosted health endpoint and metrics?

Keep three observations distinct. An external check tests public reachability. An application health event describes what the backend observed. An agent accounting record connects a particular attempt to the tutoring operation that caused it. A successful observation in one category does not establish success in the others.

For the data flow, let the public checker observe the application independently. Inside the backend, assign an opaque turn identifier, record each model attempt with its own request identifier, and carry its elapsed time and reported cost into an internal accounting record. Aggregate those records into health metrics and retain the small amount of diagnostic context needed to reconcile a surprising total. Keep lesson text and student identifiers out of this path.

The boundary is deliberate: availability answers whether the tutor is reachable; accounting answers which work contributed to a turn's cost. A health endpoint is useful evidence, but it cannot replace an observer outside the infrastructure it describes.

## Make the accounting rule executable first

The following TypeScript program is a local, runnable reconciliation example. Save it as `accounting.ts` and execute it with a TypeScript runner. It needs no credentials or network connection. Every duration and cost in the fixture is illustrative, not a measured result or vendor price. The record fields belong to this application, not to a telemetry ingestion API.

```ts
type Attempt = {
  turnId: string;
  requestId: string;
  step: string;
  elapsedMs: number;
  costUsd: number | null;
};

const attempts: Attempt[] = [
  { turnId: "turn-demo", requestId: "req-a", step: "draft",
    elapsedMs: 120, costUsd: 0.001 },
  { turnId: "turn-demo", requestId: "req-b", step: "draft-retry",
    elapsedMs: 180, costUsd: 0.002 },
  { turnId: "turn-demo", requestId: "req-c", step: "check",
    elapsedMs: 90, costUsd: null },
  { turnId: "turn-demo", requestId: "req-b", step: "draft-retry",
    elapsedMs: 180, costUsd: 0.002 }
];

function reconcile(rows: Attempt[], turnId: string) {
  const seen = new Map<string, Attempt>();
  let duplicateRecords = 0;
  for (const row of rows) {
    if (row.turnId !== turnId) continue;
    const prior = seen.get(row.requestId);
    if (prior) {
      if (prior.step !== row.step ||
          prior.elapsedMs !== row.elapsedMs ||
          prior.costUsd !== row.costUsd) {
        throw new Error(`Conflicting accounting for ${row.requestId}`);
      }
      duplicateRecords++;
      continue;
    }
    if (!Number.isFinite(row.elapsedMs) || row.elapsedMs < 0 ||
        (row.costUsd !== null &&
          (!Number.isFinite(row.costUsd) || row.costUsd < 0))) {
      throw new Error(`Invalid accounting for ${row.requestId}`);
    }
    seen.set(row.requestId, row);
  }

  const unique = Array.from(seen.values());
  const unknownCostAttempts = unique.filter(r => r.costUsd === null).length;
  return {
    turnId,
    uniqueAttempts: unique.length,
    duplicateRecords,
    summedAttemptMs: unique.reduce((sum, r) => sum + r.elapsedMs, 0),
    knownCostUsd: unique.reduce((sum, r) => sum + (r.costUsd ?? 0), 0),
    unknownCostAttempts,
    costComplete: unique.length > 0 && unknownCostAttempts === 0
  };
}

console.log(JSON.stringify(reconcile(attempts, "turn-demo"), null, 2));
```

This fixture produces 3 unique attempts, 1 duplicate record, and 390 milliseconds of summed attempt duration. The known cost subtotal is 0.003 dollars, with one attempt still missing cost evidence. The subtotal is useful; presenting it as the complete cost of the turn would be wrong.

Unknown is not zero.

The retry has a new request identifier because it represents a separate attempt. The repeated telemetry record retains its identifier because it describes work already counted. Deduplicating by the turn identifier would erase legitimate calls; counting every delivered record would count the retry twice in this illustration. Conflicting records cause an error rather than allowing arrival order to decide the ledger.

Summed attempt duration is also a specific quantity. It is not the student's end-to-end waiting time: concurrent calls can overlap, while application work between calls can add delay. Measure the complete turn separately. Keep both measurements, because reducing one slow attempt and removing an unnecessary attempt solve different problems.

This example handles duplicates within the supplied records. A production collector needs durable deduplication across deliveries and restarts, plus an explicit rule for later cost corrections. Keep the collector's own delivery failures observable, because an incomplete ledger can otherwise resemble an inexpensive tutor. Before wiring ingestion, inspect the chosen service's request schema and idempotency convention; application record names do not establish a vendor payload contract.

To check the internal collection boundary, save the following independent example as `read-metrics.ts` and run it with a TypeScript runner. Set `INFRAI_API_ORIGIN` to the service's HTTPS API origin and `INFRAI_API_KEY` to your key. This reads metrics without adding undocumented filters; it does not upload the illustrative records above or test public availability.

```ts
async function readMetrics() {
  const origin = process.env.INFRAI_API_ORIGIN;
  const apiKey = process.env.INFRAI_API_KEY;
  if (!origin || !apiKey) throw new Error("Set the API origin and key");
  const url = new URL("/v1/metrics/query", origin);
  if (url.protocol !== "https:") throw new Error("HTTPS is required");

  for (let attempt = 0; attempt < 3; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
      redirect: "error",
      signal: AbortSignal.timeout(10000)
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 2) {
      const header = response.headers.get("Retry-After");
      const seconds = header === null ? NaN : Number(header);
      const date = header === null ? NaN : Date.parse(header);
      const retryMs = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(date) ? Math.max(0, date - Date.now()) : 0;
      const delayMs = Math.max(500 * 2 ** attempt, retryMs);
      if (delayMs > 60000) throw new Error("Retry later: backoff exceeds one minute");
      await new Promise(resolve => setTimeout(resolve, delayMs));
      continue;
    }
    if (!response.ok) throw new Error(`Metrics query ${response.status}: ${body}`);
    console.log(body);
    return;
  }
}

readMetrics().catch(error => {
  console.error(error);
  process.exitCode = 1;
});
```

## Compare tools by the evidence they supply

Better Stack, Healthchecks, and Prometheus are real alternatives for parts of this design. They address different questions, so choosing solely from a feature count creates a misleading comparison. The practical constraint for a solo builder is how much operational responsibility each choice leaves behind.

| Option | Useful role in this tutor | Boundary to keep explicit |
| --- | --- | --- |
| Better Stack | External uptime checking for the public application | A reachability observation does not allocate model spending to an agent turn. |
| Healthchecks | Detecting a scheduled task that failed to send its expected heartbeat | Evidence about a scheduled task does not establish public endpoint availability or per-turn cost. |
| Self-hosted Prometheus | Instrumented application metrics, with control over the deployment | Operating the monitoring system is additional work; its location matters when judging independence from application failures. |

Choose the external uptime service first when the immediate question is whether students can reach the tutor. Add a heartbeat monitor when scheduled work, such as a lesson preparation task, needs evidence that it ran. Use self-hosted metrics when control over that deployment justifies maintaining it. These choices can coexist, but a tiny team should give every component a specific question to answer.

Infrai combines a self-describing REST API with one API key, one bill, and 295 routes across 20 modules, reducing credential management and invoice reconciliation when the tutor uses both AI runtime and internal telemetry. Public discovery supplies request and response schemas plus runnable examples, so adding internal collection starts with inspecting a capability rather than learning another SDK. Per-call cost, vendor, latency, and request metadata provides evidence to map into the application's attempt records. The limitation is scope: it is not a fit for external uptime monitoring. Use Better Stack for public probes, notifications, and the status-page workflow, Healthchecks for scheduled heartbeats, and a tracing tool for distributed span-tree analysis. The shared API is an option for lightweight internal logs and health metrics alongside those services.

For the tutor, that means the AI runtime and internal collection don't need separate service credentials or separate invoices to reconcile. The OpenAI-compatible surface also lets existing OpenAI clients use the service by configuring the base URL and API key, preserving the familiar client interface while the application keeps its own accounting record.

That makes the recommendation conditional. A team already satisfied with its internal telemetry may need only an external checker. A team that also wants internal collection through a shared API has a reason to consider that option, provided its data handling requirements fit. Consolidation reduces integration work but also concentrates dependencies. Keep the application's accounting record independent of the collector so another backend can receive the same evidence later.

## Attribute cost without turning telemetry into student records

Use request identifiers for detailed reconciliation, and keep the metric dimensions small. Prometheus instrumentation guidance warns about cardinality: a label that changes for every student or tutoring turn creates a very different workload from a bounded label such as operation type. Put detailed identifiers in an appropriately controlled diagnostic record, rather than attaching them to every time series.

Keep payloads small.

For this tutor, a useful application record can carry an opaque turn ID, an attempt ID, a step category, a timestamp, and the accounting values. Store any mapping back to an identifiable learner separately under the application's access and deletion rules. An opaque identifier can still be personal data when it is linkable; changing the spelling of an identifier does not settle that question. GDPR Article 5's data minimization principle is a reason to define the record before collecting it, rather than sending entire prompts and deciding later what was necessary.

US/EU data residency requires its own evidence. An API's existence, an application's hosting region, and the location of an external probe do not establish where telemetry is stored or processed. Before adopting a service, verify the applicable storage and processing regions, contractual commitments, subprocessors, retention, and deletion procedure. A regional residency guarantee has not been established here for any candidate. If regional handling is mandatory, treat confirmation as a selection requirement.

Detailed learner-linked logs need a particular check: require a documented deletion and retention process that meets the application's obligations before sending them to a collector. For the first implementation, prefer minimal operational records without prompts, answers, or direct student identifiers. Keep accounting corrections explicit so removing diagnostic context does not silently rewrite historical totals.

## Ship only after the evidence agrees

Before launch, confirm that an observer outside the application can check the public endpoint and that the notification path reaches its owner. Then replay the local fixture and verify that a duplicate record leaves the subtotal unchanged while a new attempt changes it. Check the complete-turn timer separately from summed attempt duration. These checks establish different properties; a single green dashboard cannot substitute for them.

Finally, review a tutoring turn with missing cost evidence. It should remain visibly incomplete. Confirm who owns collection delivery, how duplicate records survive restarts, and which approved regions receive operational data. Start with that small contract and expand collection only when a real diagnostic question demands it. For an MVP, shipping a credible subtotal is more useful than shipping an unexplained total.

## Sources

References for the monitoring roles, instrumentation guidance, and data minimization principle:

- [Better Stack uptime documentation](https://betterstack.com/docs/uptime/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Prometheus instrumentation best practices](https://prometheus.io/docs/practices/instrumentation/)
- [GDPR Article 5](https://gdpr-info.eu/art-5-gdpr/)
