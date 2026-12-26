# List Available Database Snapshots and Show Recovery Evidence for E-commerce Media (Before Approval)

TL;DR: show an operator a read-only inventory of database snapshots, each recovery point's timestamp and retention state, before the restore form can be submitted. Keep the browser out of the data path for large media uploads. The app should authorize a short-lived upload request, while a separate recovery view answers a narrower question: what can be restored, and what evidence supports that choice?

Small lists win.

The useful boundary is the control plane. A browser can ask for an inventory and upload media directly to object storage; it should not stream a 4 GB product video through the application server merely because the same screen has a restore button. The inventory response is small, cacheable for a few seconds, and auditable. The media bytes follow their own delivery path.

## The constraint that changed the design

I first treated snapshot listing as a table problem: fetch rows, sort by date, add a Restore button. That shape hides the dangerous part. An operator needs to know whether a point is complete, still retained, and appropriate for the store they are looking at. A timestamp alone is weak evidence.

For an e-commerce catalog, the inventory can carry a snapshot identifier, creation time, coverage label, retention deadline, and a state such as available or pending. Those fields are decision evidence, not a promise that a restore will succeed. The restore service must re-check authorization and current state when the operator confirms. A stale browser page must never become authority.

This also keeps upload traffic out of the app. The application creates an upload capability after checking the tenant and object metadata, then the browser sends bytes to the storage endpoint. Cross-origin rules decide whether browser JavaScript may read the response, so the policy must name the required origins and methods rather than relying on a broad wildcard. MDN's CORS guide describes that browser enforcement and the preflight exchange.

## How can operators list available database snapshots and show recovery points?

A recovery screen earns trust by making uncertainty visible. Put the newest eligible point near the top, but show enough context to catch a bad choice: the point's age, data scope, retention deadline, and whether a consistency check has completed. If a point is still being produced, disable confirmation and explain the state in plain language.

The UI can refresh the inventory and display when it was fetched. It should not claim that a point is usable merely because it appears in a list. The confirm action sends the selected identifier back to the server; the server resolves that identifier against current policy, tenant ownership, and the snapshot catalog. That second lookup is a small cost for avoiding a restore against an expired or unrelated point. Keep it boring.

Then stop.

A short, focused interface is easier to review than a dashboard full of storage internals. I would log the operator, tenant, selected point, decision, and server-side result. Keep the media upload audit separate, because a failed upload and a rejected restore have different owners and different follow-up actions.

## How do we keep the browser from becoming the data plane?

The browser needs two capabilities with different lifetimes. It needs a read permission for the inventory and a narrowly scoped upload capability for a particular media object. It does not need database credentials, a broad bucket listing permission, or a restore credential.

A generic TypeScript boundary makes that split explicit:

```ts
type SnapshotState = "available" | "pending" | "expired";

type Snapshot = {
  id: string;
  createdAt: string;
  retentionUntil: string;
  state: SnapshotState;
  scope: string;
};

type RecoveryInventory = {
  fetchedAt: string;
  snapshots: Snapshot[];
};

type RestoreDecision = {
  tenantId: string;
  snapshotId: string;
  operatorId: string;
};

function canConfirmRestore(
  inventory: RecoveryInventory,
  snapshotId: string,
  now = new Date()
): boolean {
  const point = inventory.snapshots.find((item) => item.id === snapshotId);
  if (!point || point.state !== "available") return false;
  return new Date(point.retentionUntil).getTime() > now.getTime();
}
```

This client check only improves the interface. It is not an authorization boundary. The server repeats the state and retention checks, then records the decision. If the server sees a different state, it returns HTTP 409 Conflict and tells the operator to refresh the inventory.

For uploads, issue a capability scoped to one object key, expected content type, and an expiration. The exact signing mechanism is an implementation choice; the important property is that the application handles authorization while the storage service handles bytes. Configure CORS for the actual web origin and the response headers the UI must read. A preflight failure should be observable as a policy error, rather than misreported as a database or upload outage.

## What fails in production if the list is too optimistic?

The common failure is a race: a point is listed as available, then retention removes it before confirmation. Another is scope confusion, where an operator sees a point from the wrong store because a tenant filter was applied only in the browser. A third is a partial media workflow: metadata is restored, but the large files were never copied or are still in a different retention tier.

That last case deserves a deliberate handoff. A catalog restore can make product rows visible before the associated media is readable, especially when media retention and database retention are managed by different jobs. Show that dependency beside the recovery point and keep the restore result provisional until the media check reports its own state. It gives support staff a concrete question to answer—metadata, media, or both—instead of asking them to infer health from a green button.

Treat each as a state transition with an explicit result. The restore request should be idempotent by a client-generated operation key, and the worker should publish progress that the operator can inspect. The inventory view can show the last known result without pretending that a restore is instantaneous.

Measure the things that decide whether this design is safe before copying it: inventory staleness at confirmation, rejected confirmations by reason, time spent waiting for a point to become available, upload failure rate by browser origin, and bytes transferred through the application process. Those measurements expose both access-control mistakes and delivery costs.

## A practical decision rule

Use a read-only inventory plus server-side revalidation when operators need evidence before a destructive action. Keep the list small enough to inspect, preserve the raw identifiers for audit, and make the restore service the final authority.

For the e-commerce media path, direct upload is a delivery simplification only when access is narrow and temporary. If policy requires every byte to be inspected or transformed by the application, proxying may be justified; record that as an explicit requirement rather than letting a convenient frontend route decide it. The trade-off is access control versus delivery simplicity, and the right answer depends on the measured constraint.

A restore screen should leave the operator with one clear fact: which recovery points are currently eligible and why. Everything else—upload URLs, storage headers, worker progress—should support that decision without quietly changing its meaning.

## Sources

- https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS
- https://www.rfc-editor.org/rfc/rfc9110
- https://www.rfc-editor.org/rfc/rfc7231
