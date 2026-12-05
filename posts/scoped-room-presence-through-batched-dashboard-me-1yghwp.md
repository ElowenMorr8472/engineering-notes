# Scoped Room Presence Through Batched Dashboard Metric Updates and Reconnect Handling

A dispatch dashboard can batch updates to reduce fan-out, but its room roster needs a stricter meaning of “present.” Resolve that trade-off by keeping participant leases separate from dashboard connections, then sending a fresh room snapshot after every reconnect. TL;DR: authorize each room subscription, coalesce replaceable metric values, and rebuild the displayed state after a connection gap.

For a logistics video room, a valid room token doesn't establish that a driver's video is flowing. Neither does an open dashboard connection. Presence needs a definition before it needs a transport.

The implementation below uses Node.js and Express to push batched metric updates to a dashboard channel with reconnect handling. Its main concern is what an operator may infer from an update. That matters when an online badge could influence whether dispatch waits for a driver or calls another contact.

## A room snapshot is the recovery contract

The data flow is small. A trusted backend creates a room record and separate tokens for observing the room and renewing a participant lease; incoming heartbeats update that lease, while a periodic flush sends the current roster to authorized dashboard connections. On reconnect, the subscriber receives the latest snapshot immediately. Intermediate roster states are deliberately discarded.

This is appropriate for current-state metrics. It is unsuitable for an audit trail of every join, departure, or dispatch acknowledgment. Those need a durable event history with their own delivery contract.

Keep that boundary explicit.

Here, “present” means “the server accepted an authorized heartbeat within the configured lease window.” It doesn't mean that media arrived or a human acknowledged an instruction. The WebRTC specification exposes connection states and statistics for the media connection; keeping those separate preserves the distinction between application liveness and media status [1].

## A runnable room channel with scoped tokens

Save this local demonstration server as a TypeScript module in a project with Express, its type definitions, and a TypeScript runner installed, then execute the module with that runner. The startup output contains demonstration credentials for a seeded dispatch room. Keep those credentials in the local test session.

The code uses opaque bearer tokens stored on the server. Each credential has an expiry, one room, one permission, and, for heartbeats, one participant. Creating this room record doesn't negotiate video: the application still needs signaling and WebRTC peer connection setup [1].

```ts
import express, { type Response } from "express";
import { randomBytes } from "node:crypto";

type Grant = {
  room: string;
  permission: "observe" | "heartbeat";
  participant?: string;
  expiresAt: number;
};
type Room = {
  leases: Map<string, number>;
  viewers: Set<Response>;
};

const app = express();
const rooms = new Map<string, Room>();
const grants = new Map<string, Grant>();
const leaseMs = 15_000;
const batchMs = 1_000;

function issue(grant: Omit<Grant, "expiresAt">): string {
  const token = randomBytes(32).toString("hex");
  grants.set(token, { ...grant, expiresAt: Date.now() + 10 * 60_000 });
  return token;
}

const roomId = "dispatch-loading-bay";
rooms.set(roomId, { leases: new Map(), viewers: new Set() });
const observerToken = issue({ room: roomId, permission: "observe" });
const driverToken = issue({
  room: roomId,
  permission: "heartbeat",
  participant: "driver-17",
});

app.use("/rooms/:room", (req, res, next) => {
  const token = req.headers.authorization?.replace(/^Bearer /, "");
  const grant = token ? grants.get(token) : undefined;
  const permission =
    req.method === "GET" && req.path === "/events"
      ? "observe"
      : req.method === "POST" && req.path === "/heartbeat"
        ? "heartbeat"
        : undefined;
  if (
    !grant || grant.expiresAt <= Date.now() ||
    grant.room !== req.params.room || grant.permission !== permission
  ) {
    res.sendStatus(403);
    return;
  }
  res.locals.grant = grant;
  next();
});

function frame(room: Room): string {
  const now = Date.now();
  const participants = [...room.leases]
    .filter(([, seenAt]) => now - seenAt < leaseMs)
    .map(([id, lastSeenAt]) => ({ id, lastSeenAt }));
  return JSON.stringify({ observedAt: now, leaseMs, participants }) + "\n";
}

app.post("/rooms/:room/heartbeat", (req, res) => {
  const grant = res.locals.grant as Grant;
  const room = rooms.get(grant.room);
  if (!room || !grant.participant) {
    res.sendStatus(404);
    return;
  }
  room.leases.set(grant.participant, Date.now());
  res.sendStatus(204);
});

app.get("/rooms/:room/events", (req, res) => {
  const grant = res.locals.grant as Grant;
  const room = rooms.get(grant.room);
  if (!room) {
    res.sendStatus(404);
    return;
  }
  res.setHeader("Content-Type", "application/x-ndjson");
  res.setHeader("Cache-Control", "no-store");
  res.flushHeaders();
  room.viewers.add(res);
  res.write(frame(room));
  const expiry = setTimeout(() => res.end(), grant.expiresAt - Date.now());
  res.on("close", () => {
    clearTimeout(expiry);
    room.viewers.delete(res);
  });
});

setInterval(() => {
  const now = Date.now();
  for (const room of rooms.values()) {
    for (const [id, seenAt] of room.leases) {
      if (now - seenAt >= leaseMs) room.leases.delete(id);
    }
    const payload = frame(room);
    for (const viewer of room.viewers) {
      if (viewer.writableLength > 64 * 1024) {
        viewer.destroy();
        continue;
      }
      viewer.write(payload);
    }
  }
  for (const [token, grant] of grants) {
    if (grant.expiresAt <= now) grants.delete(token);
  }
}, batchMs);

app.listen(3000, "127.0.0.1", () => {
  console.log({ roomId, observerToken, driverToken });
});
```

The 1-second batch interval, 15-second lease, 10-minute token lifetime, and 64 KiB output threshold are illustrative configuration choices, not measured operating targets. Multiple heartbeats become one current-state snapshot. Empty snapshots also get sent, so a dashboard can remove an expired participant without waiting for another join.

Each newline-delimited JSON frame completely replaces the roster. There is no replay cursor because this contract promises no replay. For a local browser test, serve the dashboard from the same origin and pass its observer token to this consumer. The callback should replace the roster atomically. Its waiting and disconnected states should label the previous roster as stale.

```ts
type Snapshot = {
  observedAt: number;
  leaseMs: number;
  participants: { id: string; lastSeenAt: number }[];
};

async function watchRoom(
  room: string,
  token: string,
  render: (snapshot: Snapshot) => void,
  state: (value: "waiting" | "live" | "disconnected" | "unauthorized") => void,
  signal: AbortSignal,
): Promise<void> {
  let delay = 500;
  while (!signal.aborted) {
    let reader: ReadableStreamDefaultReader<string> | undefined;
    try {
      state("waiting");
      const response = await fetch(
        "/rooms/" + encodeURIComponent(room) + "/events",
        { headers: { Authorization: "Bearer " + token }, signal },
      );
      if (response.status === 401 || response.status === 403) {
        state("unauthorized");
        return;
      }
      if (!response.ok || !response.body) throw new Error("Stream unavailable");
      reader = response.body.pipeThrough(new TextDecoderStream()).getReader();
      let pending = "";
      while (!signal.aborted) {
        const { value, done } = await reader.read();
        if (done) throw new Error("Stream ended");
        pending += value;
        let newline: number;
        while ((newline = pending.indexOf("\n")) >= 0) {
          const snapshot = JSON.parse(pending.slice(0, newline)) as Snapshot;
          pending = pending.slice(newline + 1);
          render(snapshot);
          state("live");
          delay = 500;
        }
      }
    } catch {
      if (signal.aborted) return;
      state("disconnected");
    } finally {
      if (reader) await reader.cancel().catch(() => undefined);
    }
    await new Promise<void>((resolve) =>
      setTimeout(resolve, delay + Math.random() * delay),
    );
    delay = Math.min(delay * 2, 10_000);
  }
}
```

A separate heartbeat producer posts with its participant credential at a cadence inside the lease window. For a local experiment, 5 seconds is a starting assumption to test against the 15-second lease. The consumer above doesn't renew participant leases.

## How should a dashboard channel handle batched metric updates after reconnect?

Only that the dashboard has obtained another authorized snapshot.

A fresh subscription is a new authorization decision. An expired credential stops the retry loop, leaving the UI to request authentication through its normal session flow. Repeatedly submitting the same rejected token consumes resources and hides the operator action needed to resume.

An interruption is different. The client labels its cached roster stale, waits with bounded exponential backoff and jitter, and tries again. The next complete line replaces that roster, including removals. Partial bytes from a previous response are discarded because every attempt creates a new parsing buffer. Transport chunks can split a JSON line; parsing each chunk independently would be a concrete implementation error.

An open response can also stall without closing. This compact consumer detects errors and stream termination; deployment needs a freshness watchdog that marks the roster stale when complete snapshots stop arriving. Set its deadline relative to the tested flush cadence and network behavior. An old green badge shouldn't survive merely because the socket hasn't reported an error.

Lease expiry has a similar interpretation. A participant may remain in a media call after application heartbeats stop. Label the lease state in terms the operator understands, and show media connectivity separately when that evidence is available [1].

## Spend bytes on useful state

Sending a full snapshot every second buys a small recovery contract at the expense of repeated bytes. That is a reasonable first implementation for a small dispatch room. As rosters and subscriber counts grow, each flush sends more duplicate data.

Measure before adding replay.

If payload size starts dominating traffic, use deltas during a healthy subscription and retain full snapshots for initialization and recovery. That introduces version tracking and gap detection, which increases the state a solo maintainer has to debug. Coalescing a numeric gauge by metric key preserves its latest value; coalescing acknowledgment events would erase meaningful actions.

The server's output threshold is a simple response to a slow consumer. Node.js exposes writable length and backpressure signals [2]. This example limits its willingness to keep a lagging subscriber attached by disconnecting it so it can obtain current state again. Production needs an explicit queue policy and tests for it. Retaining every obsolete presence snapshot in memory defeats the reason for batching.

Keep the room identifier, authorization contract, and snapshot schema in application code. Media negotiation and dashboard delivery can then change independently, provided the meaning of presence stays stable. That keeps infrastructure choices open without pretending that protocol portability eliminates operational work.

## Operational checks before dispatch depends on the badge

Start with permissions. Verify that an observer credential cannot renew a driver lease, a driver credential cannot subscribe, and either token fails for another room. Check expiry on an existing stream and a new request. Deployment needs authenticated issuance tied to actual room membership, secure token handling, and a revocation policy; the local server only seeds demonstration credentials.

Then exercise transitions. Renew a lease, stop heartbeats, and confirm that a later snapshot removes the participant. Disconnect the dashboard during that transition and verify that its first recovered snapshot includes the removal. Split one JSON line across multiple chunks. Terminate a stream halfway through a line. Test a response that stays open but stops delivering bytes.

Those cases matter more than a smooth demo.

Check proxy buffering and timeouts. Collect snapshot age, reconnect counts, authorization failures, lease expirations, and queued output bytes without logging bearer tokens. Express documents production security considerations separately from routing mechanics [3]. The sample holds rooms and grants in process memory: a restart clears that state, and multiple instances need shared authority for leases, permissions, and snapshots before serving interchangeable connections.

Finally, keep business outcomes outside this badge. Dispatch acknowledgment needs an explicit recorded action. Presence helps an operator decide whom to contact when its freshness boundary is precise and its stale state is visible.

## Sources

References for media-state boundaries, stream behavior, and server deployment considerations:

1. W3C WebRTC 1.0 specification: https://www.w3.org/TR/webrtc/
2. Node.js stream documentation: https://nodejs.org/api/stream.html
3. Express production security guidance: https://expressjs.com/en/advanced/best-practice-security.html
