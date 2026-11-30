# How to Trace Checkout Fallback Defaults When Feature Flags Go Missing

Record feature flags and their fallback defaults beside each media subscription checkout attempt before you delete or recreate a key. The deciding constraint is incident reconstruction: the evidence must explain what the application used at that moment, even after the flag's current value changes.

TL;DR: Keep the evaluated value, fallback reason, application release, and configuration revision together. Treat a missing key as a distinct outcome. A conservative fallback can keep an optional checkout enhancement disabled, but the fallback must not masquerade as a successful flag evaluation.

This experiment note proposes a local replay exercise, not a measured production result. Its acceptance condition is narrow: reconstruct three checkout attempts without consulting the current flag configuration. The example uses an optional subscription checkout enhancement; it does not let a feature flag grant access, approve payment, or decide whether a customer has paid.

## What explains a missing key when feature flags return?

A log containing only the flag key and the checkout error leaves a hole. Suppose an operator deletes a flag and later recreates the same spelling. Looking up that spelling during an investigation tells the investigator about the current configuration. It supplies no evidence of the decision attached to the earlier checkout. Even a logged Boolean is incomplete when both a configured false value and an application fallback can produce it. The operational question is whether the application deliberately selected the ordinary checkout path or selected it because the requested configuration was unavailable.

Preserve that distinction.

For a media subscription, a useful reconstruction connects the checkout attempt, the flag decision, and the eventual workflow outcome. That makes it possible to ask whether a subscription activation failure occurred on the enhanced path, on the ordinary path after a missing key, or somewhere unrelated to the flag. A flag evaluation failure and a checkout failure are separate events; recording one does not prove that it caused the other.

The exercise asks one incident-forensics question: can an investigator explain each attempt from the retained decision record? The simpler approach is to record the key and inspect its value later. The proposed approach spends a little more event space to preserve the decision itself. Its limitation is explicit: evidence from the application describes what the application saw. Establishing who deleted a key requires a separate configuration audit history.

## Step 1 Capture the decision before running checkout

Start with one application-owned boundary around flag evaluation. In this proposed contract, the adapter reports a missing key explicitly and provides an immutable configuration revision when it has one. These are requirements for this example's adapter, not promises about an arbitrary SDK.

An unavailable revision stays absent. Never manufacture one from the key name.

The TypeScript below is a complete local replay example for a TypeScript-capable runtime. All inputs are synthetic. The strings identifying revisions are fixture labels, and the three attempts illustrate a configured value, a missing-key fallback, and a recreated configuration. No network service or commercial SDK is involved.

```ts
type Lookup =
  | { kind: 'value'; value: boolean; revision: string }
  | { kind: 'missing' };

type Decision = {
  key: string;
  value: boolean;
  source: 'configured' | 'fallback';
  reason: 'resolved' | 'missing_key' | 'evaluation_error';
  revision?: string;
};

type Evidence = {
  attempt: string;
  release: string;
  decision: Decision;
  outcome: 'completed' | 'failed';
};

const key = 'subscription_checkout_enhancement';

async function evaluate(read: () => Promise<Lookup>): Promise<Decision> {
  try {
    const result = await read();
    if (result.kind === 'value') {
      return {
        key, value: result.value, source: 'configured',
        reason: 'resolved', revision: result.revision
      };
    }
    return { key, value: false, source: 'fallback', reason: 'missing_key' };
  } catch {
    return {
      key, value: false, source: 'fallback', reason: 'evaluation_error'
    };
  }
}

async function main(): Promise<void> {
  const evidence: Evidence[] = [];
  const fixtures: Lookup[] = [
    { kind: 'value', value: true, revision: 'before-delete' },
    { kind: 'missing' },
    { kind: 'value', value: false, revision: 'after-recreate' }
  ];

  for (const [index, fixture] of fixtures.entries()) {
    const decision = await evaluate(async () => fixture);
    // Replace this synthetic result with the actual checkout outcome.
    const outcome: Evidence['outcome'] = index === 1 ? 'failed' : 'completed';
    evidence.push({
      attempt: `synthetic-attempt-${index + 1}`,
      release: 'replay-build', decision, outcome
    });
  }

  const missing = evidence[1];
  const recreated = evidence[2];
  if (missing.decision.reason !== 'missing_key' ||
      recreated.decision.source !== 'configured' ||
      missing.decision.value !== recreated.decision.value) {
    throw new Error('Replay did not preserve the fallback distinction');
  }

  const unavailable = await evaluate(async () => {
    throw new Error('Synthetic evaluation failure');
  });
  if (unavailable.reason !== 'evaluation_error') {
    throw new Error('Evaluation failure was mislabeled as a missing key');
  }
  console.log(JSON.stringify(evidence, null, 2));
}

void main().catch(() => {
  throw new Error('Checkout evidence replay failed');
});
```

The judgment criterion is deliberately stronger than checking that checkout received false. Attempts two and three both receive false, while their sources remain different. The additional assertion checks that an evaluation exception does not become a missing-key diagnosis. The synthetic failed checkout is a fixture for exercising reconstruction; it is not evidence that a missing key causes a checkout failure.

This code keeps records in memory to make the exercise copyable. For deployment, capture the decision before entering the checkout branch and attach that same snapshot to the resulting workflow events. An attempt interrupted before its final outcome needs a retained start record too. Define a storage and delivery policy before treating this demonstration as incident evidence; an array disappears when its process exits.

## Step 2 Separate a missing key from an ambiguous 404

When troubleshooting a Node.js integration, write down the adapter's mapping before changing the flag. A key-not-found result belongs in the missing branch only when the integration contract identifies it as such. A bare 404 does not, by itself, establish that this particular flag was deleted. Verify which operation returned it, which environment the application requested, and what the integration's documented response means. Keep endpoint details in restricted diagnostic records when needed, rather than copying a response body into every checkout event.

Do not translate every thrown exception into missing_key. That would make a transport failure look like a deliberate configuration deletion, defeating the reconstruction this experiment is supposed to preserve. The example uses evaluation_error for exceptions; a real adapter can distinguish more causes when its contract provides reliable evidence.

Record uncertainty instead of inventing specificity.

Recreating a key changes configuration; it cannot reconstruct earlier decisions. After recreation, make a fresh evaluation and inspect the new decision record. If the integration exposes caching or asynchronous configuration propagation, include those documented boundaries in the investigation. This example makes no claim about their timing or behavior.

The conservative false default is also a design choice with a boundary. It fits an optional enhancement only if the ordinary checkout path remains valid. Test that path with the same payment and entitlement controls as the enhanced path. A fallback that bypasses a required control would be an application design error regardless of how clearly it was logged.

## Step 3 Measure the evidence before expanding collection

Before copying this design into a live checkout, replay deletion, recreation, an evaluation exception, and an interrupted attempt against the application boundary. Ask someone to reconstruct each attempt using only retained events. Passing means they can identify the release, selected path, decision source, and eventual outcome or lack of one.

The count of emitted log lines is not the acceptance criterion.

Keep collection small.

For a solo builder shipping an LLM-assisted subscription experience, extra telemetry competes with the same latency and operating budget as the feature itself. Prefer a compact decision snapshot over repeated configuration payloads or model prompts. Measure event bytes per attempt, delivery failures, and checkout latency with collection enabled before choosing retention or increasing coverage. Those are measurements to make, not benchmark results claimed here. Do not put payment details, subscriber email addresses, or raw prompt contents into this example's evidence schema.

There is a practical trade-off between retaining every decision and retaining only failures. Failure-only collection needs a way to preserve the decision until the outcome is known, including when the process stops before reporting it. Selective collection can also leave gaps when an initially successful checkout is investigated later. Set the retention and coverage policy around the incident questions the business actually needs to answer, then measure its storage cost. No universal sampling rate follows from this local replay.

For the browser side of checkout, Core Web Vitals provide a separate user-experience lens: LCP, INP, and CLS are assessed at the 75th percentile. They do not replace application decision evidence. Use that distinction when evaluating rollout impact: a reconstruction can be complete while the customer experience still needs attention, and a responsive page cannot explain why the application selected a fallback.

Ship the smallest record that passes reconstruction, then validate delivery under interruption. Keep the decision schema application-owned so the evidence survives a change in flag implementation. The useful result is an explainable subscription checkout attempt after configuration changes, with enough context to investigate and little enough data to retain deliberately.

## References

- Core Web Vitals and the 75th-percentile assessment: https://web.dev/articles/vitals
