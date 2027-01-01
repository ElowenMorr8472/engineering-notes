# Node.js Healthdesk Triage: Classify Tickets with LLM JSON Under Latency

A healthtech support classifier has a different failure budget from a demo chatbot. A wrong tag can send a medication question to the billing queue, while a slow answer makes the triage desk ignore automation. My default is a bounded, schema-validated decision path: retrieve only the relevant private notes, ask for one small JSON object, validate it locally, and route uncertain cases to a human.

**Short answer:** Keep the model's job narrow. Return a fixed tag, confidence band, and evidence references; reject malformed or unsupported values before they reach a queue. Measure agreement with reviewers and p95 latency on the same ticket set, then choose the smallest model and context window that meet both limits.

## How can Node.js classify support tickets with LLM JSON safely?

Start with a taxonomy owned by support and compliance, not by the prompt. For example, a first pass might allow `clinical-information`, `account-access`, `claim-status`, and `privacy-request`. Add `needs_human_review` as a state, rather than pretending every message fits a label. The schema should make that escape hatch explicit.

A useful result carries enough information for an operator to audit the choice without reading hidden reasoning: the selected tag, a confidence band, a short evidence quote, and the identifier of the retrieved document. The quote is a pointer for review, not a request for the model to reveal private chain-of-thought. Keep protected health information out of logs; store a ticket reference and a redacted excerpt instead.

```ts
type TicketDecision = {
  tag: "clinical-information" | "account-access" | "claim-status" | "privacy-request" | "needs_human_review";
  confidence: "high" | "medium" | "low";
  evidence: Array<{ documentId: string; quote: string }>;
};

const decisionSchema = {
  type: "object",
  additionalProperties: false,
  required: ["tag", "confidence", "evidence"],
  properties: {
    tag: { type: "string", enum: ["clinical-information", "account-access", "claim-status", "privacy-request", "needs_human_review"] },
    confidence: { type: "string", enum: ["high", "medium", "low"] },
    evidence: { type: "array", maxItems: 2, items: { type: "object" } }
  }
} as const;
```

The runtime contract is only half the control. Parse the response, validate it against the same schema, and check that every `documentId` came from the retrieval result for this ticket. A valid JSON object can still contain an invented citation or a tag that your current taxonomy has retired.

That is a hard stop.

## Why does the simple prompt fail under queue pressure?

The first implementation is tempting: put the ticket and a list of labels in one prompt, then parse whatever comes back. It fails in three predictable ways. Long retrieved passages push the label definition out of attention. A request that contains two issues receives a confident single tag. And a transient timeout gets retried with a different context, producing two incompatible decisions for one ticket.

The fix is a staged path with explicit budgets. Retrieve a small, versioned set of documents. Normalize the ticket before retrieval so an email footer does not become evidence. Ask for the contract once. If validation fails, retry with the same input and a short repair instruction; do not silently expand the context. After two failures, mark the ticket `needs_human_review`.

The cap is four documents, the retry count is two, and the shadow window is one week. Those limits are operational choices, not properties of a particular model.

That last branch protects the queue. It also makes the system measurable. I record `schema_valid`, `retrieval_count`, `input_tokens`, `latency_ms`, and `fallback_reason` with a pseudonymous ticket id. The data is enough to find a prompt regression without creating a second database of sensitive content.

## The latency budget belongs to the whole path

A model call is only one slice of the wait. Retrieval, network setup, validation, and queue writes all compete for the p95 target. Set a deadline for the complete operation, then reserve a smaller deadline for generation. If retrieval consumes the budget, return a review state rather than asking a model to classify from an empty context.

For a Node.js worker, use an `AbortController` and pass the signal through each stage that supports cancellation. Keep concurrency bounded per tenant so a burst from one clinic cannot starve another. A small in-memory queue is useful for local development, but production needs a durable retry policy and an idempotency key such as `ticketId:taxonomyVersion`.

```ts
async function classify(ticketId: string, text: string, signal: AbortSignal): Promise<TicketDecision> {
  const documents = await retrieveRedacted(text, { limit: 4, signal });
  if (documents.length === 0) return { tag: "needs_human_review", confidence: "low", evidence: [] };

  const raw = await callStructuredModel({
    input: { ticket: text, documents },
    schema: decisionSchema,
    signal
  });
  const parsed = validateDecision(raw, documents);
  return parsed.ok ? parsed.value : { tag: "needs_human_review", confidence: "low", evidence: [] };
}
```

Streaming can improve perceived progress for a dashboard, but it does not make a partial JSON decision safe to route. If a user interface consumes server-sent events, treat the final validated object as the only actionable event and discard incomplete buffers on disconnect. MDN's Server-Sent Events guidance describes the browser reconnection behavior; your worker still needs an idempotent write when a client reconnects.

Keep it boring.

## How do you test quality without leaking patient data?

Build a fixture set from de-identified tickets and synthetic edge cases. Have two reviewers label each item using the same taxonomy version, then measure agreement by tag and by the `needs_human_review` rate. A single overall accuracy number hides the dangerous class: a system can look good while missing nearly every privacy request.

Run the fixture set in CI with a recorded model response for deterministic contract tests, and run a smaller live sample on a schedule to catch provider or prompt changes. Compare confusion matrices, p95 end-to-end latency, token counts, and fallback rates. When a change improves one metric and hurts another, keep the decision rule visible in the pull request: accept a two-point agreement gain only if p95 stays under the triage desk's limit.

I also test adversarial text: quoted emails that contain fake instructions, tickets that ask for two unrelated actions, and documents with stale policy dates. Retrieval metadata should include a policy version and effective date so the classifier can select review when the evidence conflicts.

The awkward cases deserve the longest review. Consider a ticket that says a patient cannot sign in, then pastes a lab result and asks whether a value is dangerous. A single-label prompt tends to pick whichever phrase appears last. A better policy classifies the access problem only when the clinical question is absent; otherwise it returns `needs_human_review`, preserves both evidence references, and lets a trained operator split the work. That choice adds a queue hop, yet it avoids giving an account bot an implied medical role. It is slower by design.

## A runbook for shipping the classifier

Ship the smallest vertical slice first: one queue, four tags, one taxonomy version, and a review destination. Shadow it against human routing for a week. During the shadow period, operators see the proposed tag but the system does not move work automatically. That exposes label ambiguity and latency spikes before they affect patients.

Then enable automation only for high-confidence decisions whose evidence passes validation. Keep a kill switch that routes every ticket to review, and make the switch observable. Rotate prompts and schemas as versioned artifacts; a ticket classified under version 3 should remain explainable after version 4 ships.

This design has a clear limitation: strict schemas cannot repair a weak taxonomy or stale retrieval index. A rules-only router can be faster for a tiny, stable queue, while a larger model may be justified for ambiguous clinical language. The trade-off belongs in the runbook, because quality gains that breach the latency budget are not gains for the triage desk.

The practical choice is a control loop, not a model brand: narrow context, strict output, bounded retries, and a human state that is easy to reach. Before copying this design, measure it on your own de-identified fixture set. Quality and latency are properties of the entire pipeline, and the queue will reveal weaknesses that a clean notebook never shows.

There is a maintenance cost that appears after launch. Every new tag changes the confusion matrix, the reviewer guide, and often the retrieval query. I keep taxonomy changes separate from prompt changes so an incident has a plausible cause. When policy owners retire a document, the index records the effective date and the classifier receives that date alongside the text. If a result cannot be reproduced from the stored taxonomy version and document ids, it is a review case. This discipline takes a few minutes in a pull request and saves a much longer argument in an audit meeting. It also gives a solo team a safe way to say “we do not know” while the evidence is repaired.

## Sources

- https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events
- https://github.com/BerriAI/litellm
- https://json-schema.org/specification
- https://www.hhs.gov/hipaa/for-professionals/security/laws-regulations/index.html
