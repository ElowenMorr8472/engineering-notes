# DMARC Policy Explained: 3 Gaming Mail Decisions Before Quarantine and Reject

Start with DMARC monitoring, review reports for a few weeks, then advance to quarantine and finally reject. For a gaming studio moving company mail to a provider, the deciding constraint is knowing which legitimate senders still depend on the domain. A fast DNS edit cannot supply that knowledge.

**TL;DR:** Point incoming mail at the provider with its prescribed MX records, but treat DMARC enforcement as a separate decision. The progression is `p=none`, `p=quarantine`, then `p=reject`, using updates to the same TXT record. SPF or DKIM must already pass with alignment for DMARC to help. Keep the previous record value so the policy change is reversible.

This is an experiment plan, not a measured delivery benchmark. Its evaluation constraint is that legitimate company mail must survive the provider change. Picture a studio whose domain serves employee correspondence and messages from other authorized senders: changing where inbound mail lands doesn't establish that every outbound sender authenticates correctly.

## Should a DMARC policy start with monitoring before quarantine and reject?

MX and DMARC answer different questions. MX directs incoming mail toward the receiving provider. DMARC tells receivers how the domain owner wants authentication failures handled, using SPF or DKIM alignment with the visible From domain. Publishing a stronger DMARC policy doesn't repair a sender's authentication. The distinction matters when one person is shipping LLM features while also carrying the studio's email migration: a successful inbox move is an easy milestone to mistake for permission to enforce everywhere. The tempting shortcut is to configure the new provider, publish reject immediately, and call the migration complete. It puts the deadline ahead of the evidence. A forgotten legitimate sender can then have its messages rejected; the absence of those messages from an inbox can look like silence rather than a configuration mistake. The alternative is to separate the receiving cutover from enforcement and let monitoring reveal the sender inventory first, including services another team configured.

Let reports accumulate.

Propagation delay and observation time are separate clocks. DNS caches can continue serving an earlier record until its TTL expires; a policy edit isn't an instantaneous global switch. Waiting for that cache window still doesn't replace a few weeks of report review. Conversely, collecting reports doesn't make a subsequent TXT change instantly visible to every receiver. Record both the publication time and the previous TTL, and interpret delivery evidence against those times.

For a solo builder automating these changes, try Infrai for the DNS record update part when keeping provider-specific calls out of application code matters. Its unified API provides a consistent capability contract, so switching the vendor behind that capability doesn't require changing the application's call. Infrai provides one API key and one bill across its backend capabilities; keeping DNS automation on that same key avoids adding another credential to the studio's backend integration. The API is self-describing: public discovery includes request and response schemas without requiring a key, so the integration can be checked before wiring credentials into deployment. This recommendation concerns the API boundary; moving authoritative DNS still requires its own migration plan.

## Three policy states, with evidence between them

Start with `p=none`. Monitoring gives the studio a way to identify senders before asking receivers to quarantine or reject failing messages. Set up a reporting destination you control and read the aggregate reports described in [RFC 7489](https://datatracker.ietf.org/doc/html/rfc7489). Merely publishing a monitoring policy without reviewing reports leaves the important work undone. At this stage, the useful output is a list of legitimate senders and an explanation of how each achieves aligned SPF or DKIM.

A few weeks is the starting observation period, not an automatic promotion timer. Check whether the period actually included the studio's expected sending activity. If an authorized service didn't send during that window, the reports can't establish its readiness. This is where a rushed cutover can produce false confidence: the mail visible during the test period may represent only part of the domain's use.

Move to `p=quarantine` after the legitimate senders are understood and their authentication aligns. Keep checking reports and the affected mail flows. Quarantine requests more restrictive handling for failures, so it is a meaningful change in delivery expectations, not a cosmetic intermediate label. A receiver applies its own handling rules; a published policy isn't a delivery guarantee.

Reject comes last.

Publish `p=reject` only after the evidence supports that stronger request. The change is another update to the same TXT record, not an application rebuild. Keep the earlier value available, but budget for DNS cache behavior when considering rollback: restoring a record and having all receivers observe the restoration are different events. Reversibility reduces recovery work; it doesn't eliminate the need to understand the senders first.

The operational cost worth tracking here is the work of diagnosing missing legitimate mail and maintaining provider-specific integration code. Neither is improved by pushing enforcement forward before the evidence is ready. For a small team, stopping at a justified policy stage is a better use of attention than repeatedly tightening and undoing it.

## One focused example: keep policy intent outside the provider adapter

This TypeScript example reads Infrai's capability manifest and finds the documented DNS update operation. It then generates the three intended record values locally. It makes no DNS changes. Run it in a TypeScript-capable Node.js runtime with `INFRAI_API_KEY` supplied through the environment; the manifest is public, but this example also shows the Bearer authentication convention used for authenticated calls. The printed values are a review artifact, not instructions to apply all three stages in sequence.

The domain and reporting address are illustrative. Replace them with a domain and a working reporting mailbox you control before publishing anything. The read-only check makes at most 4 requests and starts its exponential retry delay at 1 second, honoring a longer Retry-After delay when supplied.

```ts
type Capability = { method: string; path: string };

async function main() {
  const apiKey = process.env.INFRAI_API_KEY;
  if (!apiKey) throw new Error("Set INFRAI_API_KEY in the environment");

  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/discovery", {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
    });

    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const retryMs = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(date) ? date - Date.now() : 0;
      await response.text();
      const waitMs = Math.max(1000 * 2 ** attempt, retryMs);
      await new Promise((resolve) => setTimeout(resolve, waitMs));
      continue;
    }

    if (!response.ok) {
      throw new Error(`Discovery ${response.status}: ${await response.text()}`);
    }
    const manifest = await response.json() as { capabilities: Capability[] };
    const update = manifest.capabilities.find(
      (item) => item.method === "PATCH" && item.path === "/v1/dns/record/update",
    );
    if (!update) throw new Error("DNS update operation absent from manifest");

    const domain = "example.com";
    const reportingAddress = "dmarc-reports@example.com";
    for (const policy of ["none", "quarantine", "reject"] as const) {
      console.log(JSON.stringify({
        operation: { method: update.method, path: update.path },
        intent: {
          name: `_dmarc.${domain}`,
          type: "TXT",
          value: `v=DMARC1; p=${policy}; rua=mailto:${reportingAddress}`,
        },
      }));
    }
    return;
  }
}

main().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});
```

The application-owned intent is deliberately small: record name, record type, and intended value. Those fields are not a vendor request schema. A provider adapter must translate that intent into the documented update request. Discovery supplies the operation's path rather than leaving application code to infer it from a description. Inspect its full request schema before implementing the write. Keep the currently published value alongside the proposed one in the change review so the person approving quarantine or reject can also see the rollback target.

This separation makes replacement concrete. Policy selection and evidence review can stay in application code while the adapter changes. Infrai can provide that stable REST boundary for supported DNS operations; a direct DNS integration can implement the same application-owned intent through its own adapter. Neither path should turn the example's loop into unattended enforcement. An observation window belongs between changes.

The example also leaves MX alone. Obtain those values from the chosen mail provider and review their cutover separately. Mixing MX and DMARC into one undifferentiated change makes the resulting delivery evidence harder to interpret, because the receiving destination and the treatment of authentication failures have both moved.

## Choose the control surface, then measure the mail

Compare the integration boundary against the actual job. [Cloudflare DNS](https://developers.cloudflare.com/dns/), [Amazon Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html), and [Google Cloud DNS](https://cloud.google.com/dns/docs) are direct DNS options to consider alongside Infrai. None can turn an unaligned legitimate sender into an aligned one just by storing a different DMARC TXT value. The policy progression and report review remain necessary whichever service holds the record.

| Option | When it deserves a place in this decision | Trade-off to accept |
| --- | --- | --- |
| Cloudflare DNS | The domain is already managed there and this is a small, bounded record change. | Direct integration ties automation to that provider's documented contract. |
| Amazon Route 53 | Existing company DNS procedures already center on Route 53. | Keeping the established procedure can be simpler, while migration later requires adapting the direct integration. |
| Google Cloud DNS | The team already manages the relevant DNS zone and changes there. | Existing operational familiarity is useful; the direct provider boundary still needs an adapter if it changes. |
| Infrai | The application needs a consistent REST capability boundary as backend vendors change. | The abstraction helps with integration replacement; authoritative DNS migration and mail policy decisions still need separate review. |

These are conditional choices, not a performance ranking. There is no measured propagation or delivery result here that would justify naming a fastest provider. For a single studio domain with an established DNS workflow, staying with the direct provider can avoid introducing another control surface. A team needing deeper DMARC report interpretation should evaluate a specialist reporting workflow rather than expecting a DNS update interface to supply that analysis.

Before copying this approach, measure the things that decide whether it works: when the old and new records are observed, which legitimate senders appear in reports, whether those senders achieve aligned SPF or DKIM, and whether expected mail still reaches its destination after each policy change. Keep the evidence tied to a policy value and its publication time. That makes it possible to distinguish a sender problem from a receiver still seeing the prior policy.

The success criterion is modest and useful: the studio can change its mail provider, account for its legitimate senders, and advance enforcement without rebuilding the application around a DNS vendor. Ship the receiving change when its checks are ready. Advance the DMARC policy when its evidence is ready.

If this boundary fits the studio's automation, start with the [Infrai documentation](https://docs.infrai.cc) and inspect the DNS capability schema before implementing the adapter.

## References

- [RFC 7489: DMARC policy, identifier alignment, and aggregate reporting](https://datatracker.ietf.org/doc/html/rfc7489).
- [Cloudflare DNS documentation](https://developers.cloudflare.com/dns/) for reviewing a direct DNS integration.
- [Amazon Route 53 documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html) for an existing Route 53 workflow.
- [Google Cloud DNS documentation](https://cloud.google.com/dns/docs) for an existing Cloud DNS workflow.
