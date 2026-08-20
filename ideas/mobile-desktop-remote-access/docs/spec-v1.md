# v1 Spec — Operator Projection

*Android client, Windows host. Project a running application's window as
native mobile UI, for checking and intervening on things in progress.*

*Last updated: 2026-08-15 · Status: draft, pre-Step-0*

---

## 1. The task

> Something I'm running on my desktop needs attention while I'm away from
> it. I want to see what state it's in and, if needed, intervene — without
> waiting for a video stream to connect, without pinch-zooming to hunt for
> a button, on whatever connection my phone happens to have.

This is a **glance-and-intervene** workflow, not a work-from-your-phone
workflow. That distinction drives every decision below.

Two properties of this task matter more than they would for general remote
access:

- **Cold-open time dominates.** The session is 20 seconds long. Time spent
  connecting, negotiating a stream and orienting yourself *is* the
  experience. Video remoting is structurally bad at this — it has to
  establish a stream before showing you anything.
- **Connectivity is bad by definition.** You're away from your desk. Tree
  deltas measured in kilobytes versus an H.264 stream is not a marginal
  advantage here, it's the difference between working and not.

This is the use case where the projection approach's two structural
advantages actually cash out. That's why it's the right v1.

### Why not just build a monitoring companion app? (Option E)

Honest answer: for the failures you can *anticipate*, a purpose-built tool
is cheaper and better. `jobwatch` already proves you know how to build one.

The argument for projection is the **unanticipated** case. A companion app
covers the states you designed for; a projected window covers whatever is
actually on screen, including the dialog box you never predicted. The
question is which failure hurts more — and for "check/fix something
running," discovering an unanticipated state is the whole reason you
looked.

Worth keeping honest: if Step 0 shows the apps you actually monitor expose
nothing useful, **option E is the correct answer** and this spec should be
abandoned rather than forced.

---

## 2. Non-goals

Explicitly out of scope for v1. This idea sprawls infinitely and most of
the ways it fails are scope failures:

- ❌ General desktop replacement — one window at a time, not a desktop
- ❌ Canvas applications (image editors, 3D, games, video) — permanently
- ❌ Multi-monitor
- ❌ File transfer, printing, clipboard sync, session recording, audio
- ❌ macOS or Linux hosts
- ❌ iOS client
- ❌ NAT traversal / relay infrastructure — LAN or Tailscale only
- ❌ Competing on video latency. **There may be no video at all in v1.**
- ❌ Generalising to arbitrary apps. One manifest, one app, deliberately.

---

## 3. Fidelity level

**L4 — reflowed projection** for the target window, per the ladder in
[`native-projection.md`](native-projection.md).

With one addition not in the original ladder: **a pixel escape hatch.** A
button that drops to a plain screenshot (or a live stream) of the real
window. This matters more than it sounds —

- it makes the failure mode graceful instead of fatal
- it makes the projection *honest*: you can always check what's really there
- it directly addresses the uncanny-valley risk, by making the projection
  something you can verify rather than something you must trust

---

## 4. Platform

| | |
|---|---|
| **Host** | Windows, via UI Automation (UIA) |
| **Client** | Android, Kotlin + Jetpack Compose |
| **Transport** | LAN first; Tailscale for remote. **No relay infrastructure.** |

Windows-only for v1 has a significant consequence: **the macOS blocking
unknown is no longer blocking.** UIA is the best-shaped of the three
accessibility APIs — it has a real whole-tree read, rooted at the desktop.
The spike goes from "go/no-go gate" to "confidence check," and "does this
generalise to macOS" becomes a later question rather than a prerequisite.

---

## 5. Architecture

```
┌─────────────────────────┐         ┌──────────────────────────┐
│  Windows host agent     │         │  Android client          │
│                         │         │                          │
│  UIA tree reader        │  tree   │  Tree → Compose renderer │
│  Window watcher         │ ──────► │  Manifest interpreter    │
│  Delta emitter          │  JSON/  │  Native mobile layout    │
│                         │   WS    │                          │
│  Action executor        │ ◄────── │  Tap → action            │
│  (UIA control patterns) │ actions │                          │
│                         │         │  [pixel escape hatch]    │
│  Screenshot on demand   │ ──────► │                          │
└─────────────────────────┘         └──────────────────────────┘
```

**Host agent — language choice:** C#/.NET is the pragmatic pick. UIA is a
native .NET citizen, and PwrMon already proves that stack. Rust is possible
via bindings but buys nothing here and costs interop friction. *Use C#.*

**Transport:** JSON over WebSocket. The payload is kilobytes; a compact
binary format is a later optimisation, not a v1 concern.

**Actions:** interventions execute as UIA **control patterns** —
`Invoke` (press a button), `Toggle`, `Value` (set text), `Selection`.
This is the part that makes it a control surface rather than a viewer, and
it's meaningfully more reliable than synthesising clicks at coordinates,
because you're invoking the control directly rather than aiming at it.

---

## 6. Interaction model

The actual design work, and the part that is genuinely yours.

**Tree → widget mapping.** Baseline rules, e.g.:

| UIA control type | Android rendering |
|---|---|
| List / DataGrid | `LazyColumn`, one row per item |
| Button | `Button`, promoted or buried per manifest |
| Text / Edit | `Text` / `TextField` |
| ProgressBar | Native progress indicator — **prominently**, this is a monitoring tool |
| Tree | Collapsible sections |
| Tab | Bottom navigation or segmented control |
| Window / Pane | A screen in a navigation stack |

**The manifest.** Hand-authored, per app. Covers what the tree can't tell
you: which elements are the *status* (promote to the top), which are the
*actions* (promote to a bottom bar), what's noise (drop), and ordering.
Per Conclusion 9 in [`NOTES.md`](../NOTES.md), this is planned from day
one rather than treated as a shortcut — both prior attempts converged here.

**Layout principle for this use case:** status at the top, readable at a
glance without interaction. Actions in a fixed bottom bar within thumb
reach. Detail behind taps. The glance case must need **zero** interaction.

---

## 7. Success criteria

The headline metric, chosen because it's where video remoting is
structurally weak:

> **Time from picking up the phone to knowing the state of the thing** —
> measured against Chrome Remote Desktop doing the same check, on the same
> connection.

Supporting measures:

- **Time-to-intervene** — phone in pocket to action taken, both tools
- **Bandwidth per check** — expect orders of magnitude, worth proving
- **Cellular / degraded-network behaviour** — the case that matters
- **Unmanifested-app behaviour** — point it at an app with no manifest.
  Is it degraded-but-usable, or useless? This is the generality probe.

---

## 8. Kill criteria

Written in advance, so they're not rationalised away later:

1. **Step 0 fails** — the apps you actually monitor expose no useful tree.
   → Build option E instead. This is a real possibility (see §9).
2. **UIA can't sustain the target window's tree** at usable rates.
   → Fall back to L2 (native chrome over video) or abandon.
3. **Time-to-state isn't better than Chrome Remote Desktop.** If the one
   thing this should structurally win at, it doesn't win at, the thesis is
   wrong for this use case.
4. **The projection can't be trusted** — if you find yourself hitting the
   pixel escape hatch every time to verify, it has failed even if it works.

---

## 9. The biggest risk, named plainly

**The apps involved in "check/fix something running" may be exactly the
apps with the worst accessibility trees.** Custom dashboards are often
custom-drawn. Electron apps are inconsistent. Applications that draw their
own pixels appear in the tree as a single opaque node with no children.

> **Update (2026-08-15): partly resolved, in our favour.** See
> [`accessibility-coverage.md`](accessibility-coverage.md). Built-in
> Windows consoles — CMD, PowerShell, Windows Terminal — **do** expose
> their content via UIA; NVDA reads them through a dedicated
> `winConsoleUIA` path. Better still, **Windows Terminal emits UIA
> notifications carrying new text as it's written**, which is a push event
> stream of terminal output: exactly what a live monitoring projection
> wants, and it removes the need to poll.
>
> The risk narrows to **third-party terminals** (PuTTY, mintty, SecureCRT
> and Tera Term all require per-app handling in NVDA) and **custom-drawn
> dashboards**. Known console rough edges: scrollback access after
> scrolling, movement by page, whitespace bounds.

This is still the most likely way this dies, and it's cheap to check
**before writing any code.**

### Step 0 — do this first, before the spike

Open **Accessibility Insights for Windows** (or `inspect.exe` from the
Windows SDK) and point it at the applications you'd actually want to check
from your phone. Look at each and ask:

- Is there a tree at all, or one opaque node?
- Is the *status* — the thing you'd want to glance at — exposed as text?
- Are the *actions* — the thing you'd want to press — exposed as invokable
  controls?

**Zero code, an hour or two, and it either validates or kills the plan.**
Everything downstream is conditional on this.

**Check NVDA's `appModules` first, for each app on your list.** If a module
exists for it, read it — someone has already worked out what that app's
tree gets wrong and how to work around it, and it's a free head start on
the manifest. `taskmgr` and `mmc` (Services, Event Viewer) both have
modules, which means they needed work *and* that the work is done and
readable. Sort your targets into **standard-controls vs. custom-drawn**
early; that one split predicts most of the outcome.

---

## Sequencing

```
Step 0  Inspect real target apps' UIA trees        ← hours, no code
   │
   ├─ nothing useful ──────────────►  build option E instead
   │
   ▼
Step 1  Spike: UIA read/sync throughput            ← days
   │
   ▼
Step 2  Host agent — tree out, actions in          ← C#/.NET
   │
   ▼
Step 3  Android client — render one manifest       ← Kotlin/Compose
   │
   ▼
Step 4  Measure against Chrome Remote Desktop      ← the honest test
```

---

## Note on purpose

The stated goal was "all of the above" — a tool you'd use, a proof piece,
possibly a product, and answering the curiosity. That's not a dodge, and
this sequence serves all four **because of its order**, not despite it:

- **Step 0** answers the curiosity for the price of an afternoon.
- **Steps 2–3** produce a tool you'd actually use, for a real friction.
- **The result demos itself** — a phone showing a desktop app as a mobile
  app needs no explanation, which is what makes it a proof piece.
- **The product path stays open** — if it works for one app, L2 (native
  chrome over video, generalising across apps) is the commercial version,
  built on the same host agent.

The order matters: each step is cheap enough to abandon, and the expensive
commitments come only after the cheap questions are answered.
