# Mobile ↔ Desktop Remote Access

Exploring what's actually possible today — and what's still missing — in
interfacing a phone with a full desktop environment. The angle is the
mobile side specifically: not "can you technically see your desktop on
your phone" (solved, badly, a dozen times over) but whether a phone can be
a first-class way to *drive* a desktop, the way Chrome Remote Desktop,
AnyDesk and RDP clients currently aren't.

## Documents

| | |
|---|---|
| **[`NOTES.md`](NOTES.md)** | The maintained working record — current thesis, standing conclusions, decisions, open questions, task list, and a dated log. **Start here.** |
| **[`docs/landscape.md`](docs/landscape.md)** | Side-by-side of eleven existing tools: transport, mobile input model, commercial shape. Plus the host-OS constraint, the iPadOS reference implementation, and prior art. |
| **[`docs/native-projection.md`](docs/native-projection.md)** | The re-rendering direction: reconstructing a live desktop session as native mobile UI instead of streaming a picture of it. |
| **[`docs/options.md`](docs/options.md)** | What we could actually build — six paths, what each costs and proves, how they sequence, and how to spec whichever one wins. |
| **[`docs/spec-v1.md`](docs/spec-v1.md)** | **The current plan.** Android + Windows, projecting a running app's window as native mobile UI for glance-and-intervene. Includes kill criteria and the no-code first step. |
| **[`docs/accessibility-coverage.md`](docs/accessibility-coverage.md)** | How much of Windows actually exposes a usable UIA tree, and how we know — including the de facto survey hiding in NVDA's source. |

## The itch

Existing remote desktop clients give you a *viewer*, not an *interface*.
You get a video of a UI built for a mouse — pixel-precise, hover-dependent,
laid out for a 27" screen — with a virtual trackpad bolted on, on a 6"
sheet of glass with no hover and a fingertip for a cursor.

## What the research found

The survey corrected the starting premise in a useful direction.

**The original claim** was that everyone just emulates a mouse. That's too
strong: Windows RDP carries **genuine multi-touch** — real touch frames
injected into the remote session, up to 10 simultaneous points, via a
dedicated protocol extension (MS-RDPEI).

**But it doesn't help,** and the reasons why are the interesting part:

1. **Faithful touch injection reproduces the problem faithfully.** A real
   touch event delivered to a Win32 app designed for a precise pointer
   still lands on a 16-pixel target with an unreachable hover state.
   Fidelity of input *transport* is not fidelity of *interaction*.
2. **Two-thirds of desktops can never have it.** macOS and Linux have no
   synthetic touch injection path and likely never will. Anything built on
   OS-level touch injection is Windows-only, permanently.
3. **Latency is already solved.** Parsec encodes in ~8 ms and lands
   ~11–13 ms glass-to-glass; Moonlight matches it, open source and free.
   Nothing is left to win there.

So the real ceiling is shared by every client on the market, in every mode:
**they all operate on pixels and coordinates, with no model of what is
actually on the screen.** None of them know a button is under the finger.

Apple solved the structurally identical problem on iPadOS — Adaptive
Precision, magnetic snapping, text-beam morphing — but only because
iPadOS *knows the semantic structure of the UI*. Every desktop OS already
exposes that same structure through its accessibility API. Nobody is
piping it to the phone.

## Current thesis

> Stream the host's accessibility tree alongside the video. That semantic
> model unlocks two things: a touch-native **input** layer (iPadOS-grade
> snapping and adaptive precision over a remote session, on Windows, macOS
> and Linux alike), and a touch-native **rendering** layer — reconstructing
> the remote UI as real mobile widgets, reflowed for a phone, instead of
> scaling down a picture of it.

One pipeline, two products. The host-side tree agent is the whole bet;
everything else is a rendering decision made on the phone, and should be
chosen per window — canvas apps stay as video, structure-heavy apps get
re-rendered.

## Status

Researched and scoped; no code yet.

**v1 target:** Android client, Windows host, projecting one running
application's window as native mobile UI — for *glance-and-intervene*
("something I'm running needs attention while I'm away from my desk"),
not for working from a phone. That use case was chosen because it's where
projection's structural advantages actually cash out: cold-open time
dominates a 20-second session, and bad connectivity is definitional.

Scoping to Windows means the macOS accessibility bottleneck no longer
blocks v1 — UIA has a real whole-tree read — and becomes a later question
about whether this generalises.

**Next step is not code.** The most likely way this dies is that the apps
worth monitoring — terminals, consoles, custom dashboards — expose poor
accessibility trees. That's a couple of hours with Accessibility Insights
to find out. See [`docs/spec-v1.md`](docs/spec-v1.md) §9 and
[`NOTES.md`](NOTES.md) for the task list and kill criteria.
