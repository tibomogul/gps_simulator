# 🛰️ FLEET-OPS — Heavy Vehicle GPS Simulator

A **single-file** heavy-vehicle GPS simulator with a real-time telemetry console and
injectable hardware failure modes. No build step, no package manager, no server — open
`index.html` and drive. It's a self-contained demo/prototype, not a production fleet system.

```
WASD / Arrow Keys → drive the truck · toggle field faults from the header panel
```

| | |
|---|---|
| **Artifact** | One self-contained `index.html` (~273 KB) |
| **Runtime deps** | None at runtime except OSM map tiles |
| **Vendored offline** | Leaflet 1.9.4 (JS+CSS) and both fonts inlined as base64 |
| **Build pipeline** | ✗ — zero-build by design |
| **Dev execution time** | **~50 minutes**, end to end, distracted |
| **Workflow** | Driven entirely via agentic iteration with **Claude Code** |

---

## Features

- **Vector physics engine** — acceleration/braking curves, rolling resistance, speed-scaled
  steering authority, and smooth heading interpolation. The marker never teleports.
- **Custom SVG asset** — a top-down garbage truck that smooth-rotates to its true bearing.
- **Live data stream console** — a mock black-box transmitter emitting a fixed JSON
  telemetry contract at 2 Hz, with syntax highlighting and an auto-following log.
- **Injectable hardware faults** — *4G Signal Dropout* and *GPS Multipath Jitter*, simplified
  models of real field failures to illustrate graceful degradation.
- **Fully offline-capable** — the engine and fonts are vendored inline; only the street
  imagery is fetched live.

---

## 1. Architecture Overview

The application is a tight loop of three cooperating subsystems, all inside one file.

```
 ┌─────────────────────────────────────────────────────────────────┐
 │  requestAnimationFrame(frame)         ← single render clock       │
 │     ├── step(dt)   physics + heading integration + jitter         │
 │     └── render(dt) marker / camera / HUD / accuracy ring          │
 │                                                                   │
 │  setInterval(500ms)  black-box transmitter  → live log | buffer   │
 └─────────────────────────────────────────────────────────────────┘
```

### 1.1 Vector heading mathematics

State is integrated in **SI units (metres · seconds · radians)** and only projected to
WGS-84 degrees at the final step. `heading` is a true bearing — `0 = North`, increasing
clockwise.

**Longitudinal model.** Throttle, service brake, and rolling resistance act on a signed
scalar `speed`, clamped to a multi-ton envelope:

```
maxFwd 50.0 m/s (~90 km/h) · maxRev 6.0 m/s · accel 3.0 · brake 8.5 · roll 2.2  (m/s²)
```

**Steering with road-speed authority.** A heavy vehicle cannot pivot in place. Yaw rate is
gated by current speed and inverts under reverse, so the truck arcs realistically:

```js
authority = min(1, |speed| / turnRef)          // turnRef = 6 m/s
heading  += steer * turnRate * authority * sign(speed) * dt   // turnRate = 1.05 rad/s
```

**Position integration via true bearing.** The signed distance for the tick is decomposed
into north/east components and projected onto the ellipsoid (`EARTH = 6 378 137 m`), with the
longitude term corrected by `cos(lat)`:

```js
dist = speed * dt
dN   = dist * cos(heading)            // metres north
dE   = dist * sin(heading)            // metres east
lat += (dN / EARTH) * RAD2DEG
lng += (dE / (EARTH * cos(lat))) * RAD2DEG
```

**Smooth icon rotation.** The displayed bearing chases the true bearing through an
angle-wrapped lerp, so the sprite glides through the shortest arc (no 359°→0° spin):

```js
diff = atan2(sin(heading - dispHeading), cos(heading - dispHeading))   // → [-π, π]
dispHeading += diff * min(1, rotLerp * dt)                             // rotLerp = 9
```

### 1.2 Mock hardware transmission loop

A second clock emulates a fleet black-box transmitter, decoupled from the render loop and
running at a fixed **2 Hz (every 500 ms)**:

- **While moving** → emit a packet every tick.
- **While idle** → throttle to a heartbeat (~every 2 s) so the link stays observably alive.

Every packet conforms exactly to the on-the-wire data contract — values are real numbers,
the timestamp is true ISO-8601 UTC:

```json
{
  "timestamp": "2026-05-29T06:03:41.451Z",
  "device_id": "JJ-TRK-999",
  "gps":     { "lat": -27.470123, "lng": 153.021987 },
  "metrics": { "speed_kmh": 29.9, "heading_deg": 69 },
  "status":  "MOVING"
}
```

The transmitter reports the **measured fix** (`REP`), not the true integrated position —
which is what makes the GPS-jitter fault visible *in the data itself*, similar to how a real
receiver behaves.

---

## 2. How it was built

> A short, honest note on the workflow — included because it's part of what this repo is
> meant to illustrate, not as a benchmark.

This project was built in a single sitting of roughly **50 minutes**, using **Claude Code**
to do the implementation while a developer set the requirements, reviewed the output, and
defined the acceptance bar. Your mileage will vary — it's a small, well-scoped, single-file
project with no integration surface, which is close to the ideal case for this kind of
workflow.

The work happened in four small increments, each reviewed before moving on:

| Increment | What was added |
|---|---|
| Physics engine | Vector heading integration with the `cos(lat)` longitude correction |
| Offline packaging | Leaflet + fonts vendored inline as base64 |
| Telemetry | The fixed JSON contract and the 2 Hz transmit loop |
| Failure modes | The OU jitter model and the dropout buffer/flush engine |

A few things worth being concrete about:

- **Verification was part of the loop, not an afterthought.** The JSON contract, the
  buffer/flush ordering, and the jitter statistics were each checked with small Node
  harnesses. That caught a real bug: the multipath noise term was first scaled by `dt`
  instead of `√dt`, which collapsed the variance and made it frame-rate dependent. It was
  fixed and re-checked at 30/60/144 fps.
- **It has not been browser-tested end to end in this environment.** The math and the
  buffer/flush logic were unit-checked and the full script was syntax-checked, but the live
  rendering (map, HUD, animations) should be eyeballed in a browser before you rely on it.
- **Scope is deliberately small.** One file, one render clock, a clean split between *true*
  and *reported* state. That's what kept it tractable in the time available — and it's also
  why none of this should be read as a claim about larger or production codebases.

---

## 3. Scar Tissue Implementations — surviving 4G signal decay

> "Scar tissue" = the unglamorous code that exists because the field is hostile. Trucks
> drive through tunnels, basements, and dead zones, so a telemetry client that silently
> *drops data* when the link goes down has a real problem. This is a simplified model of
> handling that gracefully.

### The failure being modelled

Cellular backhaul on a moving heavy vehicle is **intermittent by nature**. When 4G decays,
a naïve implementation does one of two bad things: it blocks on a dead socket, or it silently
drops the packets it can't send. Both corrupt the trip record.

### The defensive design

Toggling **4G Signal Dropout** puts the client into a degraded-but-honest mode:

1. **Stop pretending the link is alive.** The chase camera freezes (`render()` skips
   `map.panTo`), the status badge flips to a pulsing `NO SIGNAL`, and a HUD warning + screen-edge
   vignette make the degraded state impossible to miss. The truck keeps *physically* moving;
   the operator can see the live map is stale.
2. **Never drop a packet — buffer locally.** The transmitter keeps generating packets on
   schedule, but instead of writing them to the stream it pushes the raw JSON string into an
   in-memory ring:

   ```js
   if (faults.dropout) {
     txBuffer.push({ pkt: pingCount, ts, moving, payload });   // payload = JSON string
     updateBufferUI();                                          // BUF counter ticks up
     return;                                                    // do NOT touch the live link
   }
   ```

   Sequence numbers (`pkt`) keep incrementing through the outage, so the record has **no
   gaps and no ambiguity** about what happened while dark.

3. **Flush atomically on reacquisition.** When the link is restored (toggle off), the buffer
   is replayed to the stream **in order, in one batch**, fenced by a visible marker, then
   cleared in place:

   ```js
   function flushBuffer() {
     if (!txBuffer.length) return;
     appendDivider(`◀◀ LINK RESTORED — FLUSHING ${txBuffer.length} BUFFERED PACKET(S)`);
     for (const e of txBuffer) renderRow(e.pkt, e.ts, e.moving, e.payload, /*buffered*/ true);
     txBuffer.length = 0;            // clear the buffer in place
   }
   ```

   Replayed packets are tagged `⟲ … REPLAYED` so the timeline distinguishes *buffered-then-sent*
   from *live* — auditable after the fact.

### Why it's shaped this way

- **No data loss across an outage** *(within a session)* — the buffered packets are replayed
  in full once the link returns.
- **Ordering and identity preserved** — monotonic packet IDs and in-order flush.
- **Composable with degradation, not just loss** — enable jitter *and* dropout together to
  simulate losing signal under heavy canopy: the client buffers the *noisy* fixes and replays
  exactly what the receiver measured. The buffer doesn't second-guess data quality; it
  preserves what was recorded and leaves interpretation to downstream.

**Scope and caveats (it's a model, not hardened infrastructure):** the buffer is plain
in-memory state — it's session-scoped and lost on page reload, has no persistence or upload
retry, and isn't bounded, so a very long simulated outage grows it without limit. A real
device would add durable storage, backpressure, and reconnection logic. The point here is to
demonstrate the *shape* of graceful degradation, not to ship a field-ready transmitter.

Behaviour verified in isolation: `[1, 2]` transmitted live → 3 packets buffered during the
outage → flush yields `[1, 2, R3, R4, R5]` with the buffer emptied.

---

## Quick start

```bash
# there is no step. open the file.
open index.html          # macOS
# or just double-click index.html in any modern browser
```

| Control | Action |
|---|---|
| `W` / `↑` | Throttle |
| `S` / `↓` | Brake → reverse |
| `A` `D` / `←` `→` | Steer (authority scales with speed; inverts in reverse) |
| Header toggles | Inject *4G Signal Dropout* / *GPS Multipath Jitter* |

> **Network note:** the engine and fonts are vendored inline and run with zero network. The
> only live fetch is OpenStreetMap street imagery — offline, you get the dark console
> background and a fully functional truck, HUD, and telemetry stream.

---

## Project layout

```
gps_simulator/
├── index.html     ← the entire application (UI · physics · telemetry · faults · vendored deps)
└── README.md
```

*Built in ~50 minutes via agentic iteration with Claude Code.*
