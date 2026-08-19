# Options and Outlook

*What we could actually build, what each costs, and what each proves.*

*Last updated: 2026-08-15 · Status: decision framework, awaiting inputs*

---

## First: what problem is this solving?

Worth being blunt, because the answer changes almost every downstream
decision and **we haven't established it yet.**

"High fidelity mobile access to a desktop" is a *means*. The end is some
task you want to do from a phone and currently can't stand doing. Until
that task is named, every choice below is being made in the dark:

- Which app to target first
- Which platform pair to build for
- Which gestures matter and which are decoration
- What "better" even means, and how we'd know we got there

**The single highest-value input right now is a concrete answer to: what
do you want to do from your phone, on a real occasion, that current tools
make miserable?** Not a category — an actual remembered instance.

Everything else in this document is stable regardless of that answer. Only
the recommendation moves.

---

## The one asset every path shares

**A host-side agent that reads the desktop's accessibility tree and
streams it to a phone.**

That's the bet. It is the only genuinely new component, it's what nobody
in the landscape has, and every option from L1 to L4 is a rendering
decision made on top of it. If it works, several products become possible.
If it can't sustain interactive rates, the ambitious half of this idea
dies and we're left with incremental improvements over existing clients.

**Which is why the honest first move is to find out, before building
anything that assumes the answer.**

---

## The options

### A — The spike (truth-finder)

**Build:** a measurement harness only. Walk the accessibility tree on
Windows (UIA) and macOS (AXUIElement); measure two things separately:
1. Hit-test latency for a small region around a point — can we answer
   "what's under the finger?" at 60 Hz?
2. Cost of holding a full focused-window tree in sync as it changes — the
   harder requirement, needed for any projection.

**Output:** a number and a decision. Not a product.

**Cost:** days, not weeks.
**Proves:** whether the rest of the roadmap is real.
**Risk:** none, beyond the time.

> This is a prerequisite for C and D, not an alternative to them.

---

### B — L1: assisted pixels

**Build:** existing video stream (Moonlight/Sunshine or FreeRDP) + tree
sidecar → phone client does magnetic snapping, adaptive precision,
text-aware selection over the video.

**Cost:** weeks–months.
**Proves:** the input thesis — that semantic assistance makes touch-driving
a desktop feel materially different.
**Strength:** most general; works on any app the tree can see.
**Weakness:** **hardest thing here to demo.** "The cursor is better" is a
subtle claim. It needs measurement (time-to-target, error rates) to
substantiate, because a video of it looks like a video of a normal remote
desktop. That's a real problem for a portfolio piece or a pitch.

---

### C — L2: native chrome over video

**Build:** video for the content area, but menus, dialogs, file pickers and
comboboxes intercepted from the tree and rendered as **native mobile UI**.

**Cost:** weeks–months.
**Proves:** the hybrid model, on the mechanism Citrix already validated.
**Strength:** immediately, obviously better — menus and dialogs are the
single worst part of touching a desktop app. Degrades gracefully to plain
video. Doesn't require solving salience at all.
**Weakness:** less of a "whoa" than D; it's a very good improvement rather
than a different category of thing.

> Safest first *shipping* surface.

---

### D — L4: full projection of one app

**Build:** pick one high-structure, low-canvas application — a file
manager, a mail client, a settings window, a form-heavy tool — and project
it *completely*, reflowed for a phone, from a hand-authored manifest.

**Cost:** weeks–months; more contained than it sounds if the app is chosen
well.
**Proves:** the projection thesis, and produces something **no existing
client can imitate.**
**Strength:** the demo is self-evident. You hold up a phone showing a real
desktop app as a real mobile app. Nobody needs the concept explained.
Sidesteps salience entirely — one manifest is a day's work.
**Weakness:** narrow by construction; says nothing about whether it
generalises. And per the hopTo evidence, generalising is exactly the part
that has defeated people before.

> Best *proof*. Not the best product.

---

### E — Don't remote the desktop at all

Worth naming because it's the option that never appears on these lists.

If the real need is "do *this specific thing* from my phone," the shortest
path is sometimes a purpose-built mobile companion for that one workflow —
talking to the desktop app's files, API, or state directly — rather than a
general remoting layer with a semantic overlay.

**Cost:** much less than anything above.
**Proves:** nothing about the thesis.
**Worth considering seriously if** the answer to "what do you want to do
from your phone" turns out to be narrow. It would be a shame to build an
accessibility-tree streaming platform to solve something a 400-line app
solves better.

---

### F — Publish the analysis

**Build:** nothing. Turn the landscape + thesis into a public write-up.

**Cost:** days.
**Proves:** nothing technically — but the research already done is
genuinely good, most of it isn't written down anywhere public, and "here
is why remote desktop on phones is bad, and here is the specific thing
that would fix it" is a strong piece of public thinking.
**Note:** available *now*, from work already done, and it doesn't compete
with any other option — it runs in parallel.

---

## How these actually sequence

They're not five alternatives. They're a dependency graph:

```
        ┌──────────────────────────────┐
        │  A — spike (days)            │  ← do this first, always
        └──────────────┬───────────────┘
                       │
        pass ──────────┴────────── fail
          │                          │
    ┌─────┴─────┐              ┌─────┴─────────────┐
    │           │              │  Windows-only,    │
    ▼           ▼              │  or fall back     │
┌───────┐   ┌───────┐          │  to B/E           │
│ C: L2 │   │ D: L4 │          └───────────────────┘
│ ship  │   │ prove │
└───────┘   └───────┘

        F — publish (parallel, anytime)
        E — reconsider if the real need turns out narrow
```

**A gates everything. F is free. C and D are the real fork.**

---

## The C-vs-D fork, stated honestly

| | C — native chrome | D — project one app |
|---|---|---|
| Demo quality | Good | **Self-evident** |
| Generality | Broad | Narrow |
| Salience problem | Avoided | Avoided (manifest) |
| Path to a product | **Clear** | Unclear |
| Path to a portfolio piece | Decent | **Strong** |
| What it risks | Being merely "a nicer client" | Being a beautiful one-off |

The asymmetry that matters: **C is the better product, D is the better
proof.** If the goal is to ship something people use, C. If the goal is to
demonstrate that a real gap exists and can be closed — to yourself, or
publicly — D, and it isn't close.

---

## How to spec this, once the fork is chosen

A spec for this should be short and should include these, in order:

1. **The task.** One concrete scenario, written as a story. "I'm away from
   my desk and I need to ___." Everything else derives from it.
2. **Non-goals.** Critical — this idea sprawls infinitely. Explicitly rule
   out: canvas apps, multi-monitor, file transfer, session recording,
   whatever else isn't the task.
3. **Fidelity level.** L1 / L2 / L4, per the ladder in
   [`native-projection.md`](native-projection.md).
4. **Platform pair for v1.** One phone OS, one desktop OS. Not two.
5. **Architecture.** Host agent responsibilities, transport choice
   (probably borrowed), client responsibilities.
6. **The interaction model.** The actual design work: either the gesture
   vocabulary (L1/L2) or the projection and reflow rules (L4). This is the
   part that is genuinely hard and genuinely yours.
7. **Success criteria.** How do we know it's better? Note the asymmetry —
   L4 can be judged by "could you complete the task at all," while L1 needs
   real measurement (time-to-target, error rate) because the improvement
   is subtle by nature.
8. **Kill criteria.** What result makes us stop. Given a known blocking
   unknown, this deserves to be written down in advance rather than
   rationalised later.

---

## Recommendation

**Do A now regardless.** It's days of work, it's a clean result either way,
and every other decision is currently being made without it.

**Run F in parallel** if there's any appetite — the research is already
done and it costs almost nothing to write up.

**Hold the C/D fork** until two things are known: the spike result, and
the answer to the task question at the top of this document. Choosing
between them now would be choosing before the two most informative facts
are in hand.

**Current lean, subject to both:** D, on a Windows host, projecting one
structure-heavy app. Rationale: the spike is likeliest to pass on Windows
UIA, the demo is unambiguous, the manifest approach has the most historical
evidence behind it, and a self-evident result is worth more right now than
a broad-but-subtle one. C remains the better answer if this ever becomes a
product rather than a proof.
