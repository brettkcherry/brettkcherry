# Working Notes

Running record for this project: what we've concluded, what changed our
minds, what's still open. Maintained as we go — newest entries at the top
of the log, but the standing sections (thesis, decisions, open questions)
are kept current in place rather than appended to.

**Convention:** when a finding overturns something we previously believed,
don't delete the old belief — strike it and record why. The reasoning trail
is the point.

---

## Current thesis

> Every remote desktop client operates on **pixels and coordinates with no
> model of what is on the screen**. Stream the host's accessibility tree
> alongside the video, and that model unlocks two things: a touch-native
> *input* layer (iPadOS-grade snapping and adaptive precision over a remote
> session), and a touch-native *rendering* layer (reconstructing the remote
> UI as real mobile widgets instead of scaling down a picture).

**One pipeline, two products.** The host-side tree agent is the whole bet;
input assistance and native projection are both just rendering decisions
made on the phone with the same data. See
[`docs/native-projection.md`](docs/native-projection.md).

**Confidence: medium-high on the diagnosis, unproven on the remedy.** The
gap is real and well-evidenced. Whether the remedy is *fast enough* is
unknown and is the first thing to test (see Open Question 1).

---

## Standing conclusions

1. **Transport and latency are solved; stop thinking about them.** Parsec
   encodes in ~8 ms and lands ~11–13 ms glass-to-glass on wired LAN;
   Moonlight/Sunshine matches it and is open source and self-hostable. Any
   pitch built on "lower latency" is competing with free software at the
   frontier. Build *on* this layer, don't rebuild it.

2. **The input ceiling is shared and it is semantic, not mechanical.**
   Every client — pointer-emulating or touch-injecting — defines its
   gestures in screen coordinates, because coordinates are all it has.
   None of them know a button is under the finger.

3. **Direct touch injection is a host-OS capability, and it isn't the
   answer anyway.** Windows accepts real injected multi-touch via MS-RDPEI
   (up to 10 points). macOS and Linux have no equivalent and likely never
   will. But even where it works, injecting faithful touch into a Win32 app
   built for a precise pointer with hover states reproduces the problem
   faithfully — 16 px targets are still 16 px. *Fidelity of input transport
   is not fidelity of interaction.*

4. **Apple already proved the remedy works — locally.** iPadOS 13.4's
   Adaptive Precision, trajectory-based magnetic snapping, text-beam
   morphing and behind-the-label pointer rendering are exactly the
   behaviours needed. Apple can do it *only* because iPadOS knows the UI's
   semantic structure. That knowledge is what a remote client lacks, and
   the accessibility tree is where it already exists on every desktop OS.

5. **The market is priced for IT support seats, not for people trying to
   work from a phone.** TeamViewer at $24.90/mo entry (~$10.4k/yr real
   median spend with add-ons) and AnyDesk at $14.90–28.90/mo are support
   tooling. Jump Desktop — one-time fee, 4.5★ over 1,600+ ratings, beloved
   specifically for its *input handling craft* — is the evidence that a
   prosumer segment exists and rewards exactly the thing we'd be building.

6. **The free tier is strong.** CRD, Moonlight and RustDesk are all free
   and genuinely good. "Competent" is not a product here; the thing has to
   be visibly better at something specific.

7. **The tree pipeline is the platform; rendering is a mode.** Once the
   phone holds a live semantic model, drawing native mobile widgets from it
   is no harder than using it to snap a cursor. A screen reader already
   proves the tree carries enough to reconstruct usable interaction from
   scratch — we'd be doing the same transform, targeting touch instead of
   audio. Mode should be chosen **per window**: canvas apps (photo editors,
   3D, games) stay on video forever; structure-heavy apps (file managers,
   mail, settings, forms) should be fully re-rendered and reflowed.

8. **This has been tried twice and faded twice — and neither failure was
   primarily technical.** Citrix's XenApp 6.5 Mobility Pack (2011)
   auto-rendered Windows dialogs, menus and comboboxes as native mobile
   controls. hopTo Work's "MAX" (2015) pitched the fuller version almost
   verbatim: transform existing Windows apps into touch-friendly mobile
   apps *without modifying the app*. Both reached users only through an
   enterprise app-virtualisation stack that had to be bought and deployed
   first; both predate rich accessibility trees, capable phones, any real
   desire to work from a phone, and any fallback for non-standard controls.
   Vision models are the genuinely new ingredient — they supply the
   fallback neither had — and the distribution story inverts when the host
   agent installs on a machine the user already owns. **The failures are
   evidence about their era's conditions, not proof the idea can't work.**

9. **Per-app work is required. Treat this as settled, not assumed.**
   Three independent parties converged on it across three decades: Citrix
   via an ISV SDK; hopTo via app-specific builds (a dedicated "MAX-IE",
   which a general transform wouldn't need); and **NVDA — free, open
   source, decades old, with every incentive to prefer a general solution —
   ships ~78 hand-written per-application modules.** Plan for hand-authored
   manifests from day one; automatic salience ranking is what *shrinks* the
   manifest later, not what gets it working first.

10. **NVDA's `appModules` directory is the survey nobody published.**
    There is no WebAIM-Million equivalent for Windows desktop
    accessibility. But NVDA's per-app modules are a list, maintained by
    people whose daily computing depends on its accuracy, of which Windows
    apps don't just work — and each module is a readable, working,
    open-source head start on our manifest for that app. **Check it before
    inspecting anything by hand.**

11. **Terminals are better than feared; the tree-only assumption is
    worse.** Built-in consoles (CMD, PowerShell, Windows Terminal) expose
    content via UIA, and **Windows Terminal emits UIA notifications
    carrying new text as it's written** — a push event stream of terminal
    output, which is exactly what a monitoring projection wants and removes
    the need to poll. Conversely, the agent-benchmark world (OSWorld,
    WindowsAgentArena, WindowsWorld, UI-CUBE) has independently concluded
    that a11y trees alone are insufficient for dense professional UIs and
    pairs them with pixel detectors. **The hybrid is the design, not a
    concession** — which retroactively justifies the spec's pixel escape
    hatch as a core component rather than a safety valve.

---

## Decisions made

| # | Decision | Date | Rationale |
|---|---|---|---|
| D1 | Scope the exploration to the **mobile input model**, not general remote desktop | 2026-08-15 | Everything else in the stack is commoditised or solved |
| D2 | Treat **transport as a dependency, not a deliverable** — assume Moonlight/Sunshine or WebRTC underneath | 2026-08-15 | Conclusion 1; no reason to rebuild a solved layer |
| D3 | Keep documentation in-repo and maintained rather than in a single sprawling README | 2026-08-15 | User request; premise + landscape + notes have different lifecycles |
| D4 | Treat **native projection as part of this project, not a spin-off** | 2026-08-15 | It rests on the identical host-side tree agent; splitting them would duplicate the only hard part |
| D5 | **Build and de-risk the host-side tree agent first**, before committing to any rendering approach | 2026-08-15 | Both branches depend on it and nothing else does |
| D6 | **v1 use case is glance-and-intervene** — "check/fix something running" — not work-from-your-phone | 2026-08-15 | User's answer. It's the case where projection's structural advantages (cold-open time, tiny bandwidth) actually cash out |
| D7 | **v1 platform pair is Android + Windows** | 2026-08-15 | Kotlin already in the stack; UIA is the best-shaped accessibility API. **Consequence: the macOS blocking unknown stops blocking v1** and becomes a later generality question |
| D8 | **Step 0 is UIA inspection of real target apps, before any code** | 2026-08-15 | The likeliest death is that monitoring-type apps expose poor trees. Hours with Accessibility Insights either validates or kills the plan |
| D9 | Host agent in **C#/.NET**, client in **Kotlin/Compose** | 2026-08-15 | UIA is a native .NET citizen; PwrMon proves the stack. Rust buys nothing here and costs interop friction |

---

## Changed our minds

**2026-08-15 — the original premise was too strong.**

> ~~"Every existing remote desktop client treats mobile as an afterthought:
> a video stream of a pointer-and-keyboard UI, with a virtual trackpad
> bolted on."~~

Not quite right. Microsoft's RDP stack carries **genuine multi-touch**
(MS-RDPEI): touch frames are captured on the phone, sent over a dynamic
virtual channel, and injected into the remote Windows session as real touch
events, up to 10 simultaneous points, with SHIFT/ALT modifiers able to
accompany gestures. Chrome Remote Desktop exposes the same capability, but
only when the host is Windows.

**The correction improved the idea rather than damaging it.** The right
statement of the problem is not "they emulate a mouse" but "they operate on
pixels with no model of the screen" — which is true of *all* of them,
including the touch-injecting ones, and which explains why real touch
injection still doesn't feel good. It also revealed that macOS and Linux
hosts are permanently locked out of the injection path, making a
semantic approach the *only* route to touch fidelity there.

---

## Open questions

**1. Can macOS's accessibility API keep up? — BLOCKING, and now blocking two things**
macOS `AXUIElement` has **no API to read the whole tree**; every attribute
must be read individually. Windows UIA and Linux AT-SPI2 are both better
shaped for this. If per-attribute reads are too slow to maintain a live
semantic model at interactive rates, the cross-platform argument collapses
and the idea shrinks to Windows-only. **This is the first thing to
prototype — it can kill or halve the concept, so test it before anything
else.**

Native projection raises the bar: input assistance might survive on
*partial* reads (hit-test a small region around the finger), but projection
needs the **entire window's** structure, continuously. So the spike should
measure both — "can I hit-test locally at 60 Hz" and "can I hold a full
window tree in sync" are different questions with possibly different
answers, and the second one is the one that gates the more interesting
product.

**6. The salience problem — the hard one for reflowed projection.**
The tree says *what* exists, never *what matters*. A desktop toolbar has
thirty equal-weight buttons; a phone has room for five, and no accessibility
API will tell you which five. Candidate answers ranked by how much I'd trust
them: observed per-user usage → offline model-ranked control importance
cached per app → hand-authored manifests for the top ~50 apps → pure
heuristics. The Citrix lesson rules out anything needing app-vendor
cooperation. Note that hand-authored manifests, though unglamorous, are the
only option that works on day one — and they make a single-app wedge
cheap (see Q3).

**2. What's the degradation story?**
Accessibility trees are unreliable in exactly the applications people care
most about: Electron apps, custom-rendered editors, canvas UIs, games,
nested remote sessions. Falling back to raw coordinates needs to be
graceful and probably invisible. Open question whether an on-device vision
model could fill the gap for tree-less surfaces, or whether that's a
latency non-starter.

**3. Wedge: general desktop control, or a narrow vertical?**
A tighter target (remote-driving a code editor; presentation control;
a single creative app) makes the gesture vocabulary tractable to design
*well* before generalising. Undecided. Leaning narrow, on the grounds that
a gesture vocabulary is a design problem and design problems don't
generalise from nothing.

Native projection sharpens this considerably. **Fully projecting one
high-structure, low-canvas app** — a file manager, a mail client, a
settings window, a form-heavy internal tool — sidesteps salience entirely
(one hand-authored manifest is a day's work) and produces something
*demonstrably impossible* with any existing client. No amount of gesture
polish on assisted-video ever gets that reaction, because a better cursor
still looks like a cursor. Current best guess at the wedge, pending the
Q1 spike.

**4. How bad is the install friction?**
The macOS accessibility permission prompt is a genuine conversion cost, on
top of installing a host agent at all. Worth knowing what fraction of the
target audience would clear it.

**5. Prior art — needs a real read, not a search.**
US 7,676,549 (accessibility node tree in remote terminal sessions) and
US 9,904,461 B1 (remote text selection from a touchscreen) are close.
US 11,256,528 / 12,210,888 (individual application window streaming) sit on
the window-navigation idea. Cursor snapping generally is decades old and
originates in accessibility research, so snapping alone is not the
differentiator — the realtime-semantic-tree-over-a-stream combination
would have to be.

---

## Task list

- [ ] **STEP 0 — inspect the real target apps' UIA trees.** Accessibility
      Insights for Windows (or `inspect.exe`) pointed at the applications
      you'd actually want to check from your phone. For each: is there a
      tree at all? Is the *status* exposed as readable text? Are the
      *actions* exposed as invokable controls? **Hours, no code, and it
      validates or kills the plan.** Everything below is conditional on it.
      *Check NVDA's `appModules` for each app first — a module means the
      diagnosis is already done and readable.*
- [ ] Read `nvda/source/NVDAObjects/UIA/winConsoleUIA.py` and the
      `nvda-console-toolkit` add-on before writing any console handling.
      They are working implementations of the exact problem, and they
      encode the known rough edges (scrollback, page movement, whitespace).
- [ ] Recount NVDA's appModules from a clone before quoting "~78"
      anywhere public — the directory listing may have been truncated.
- [ ] **Hands-on comparison.** The proprietary tools (TeamViewer, AnyDesk,
      Splashtop, NoMachine) have undocumented gesture vocabularies and
      unpublished latency. Searching has hit diminishing returns — this
      needs a phone, a desktop, and an afternoon. Same for verifying Jump
      Desktop's Fluid claims (60 fps, ~1/10 RDP/VNC bandwidth), whose
      vendor page was unreachable from this environment.
- [ ] **Spike: macOS AXUIElement read throughput** (Open Question 1) —
      *highest priority, gates everything.* Measure two separate things:
      (a) hit-test latency for a small region around a point, (b) cost of
      holding a full focused-window tree in sync as it changes.
- [ ] **Spike: Windows UIA equivalent**, for a baseline comparison.
- [ ] Read the patents in `docs/landscape.md` §7 properly — now including
      US 11,256,528 / US 12,210,888 (individual application window
      streaming), which sit directly on the projection idea.
- [ ] Pick the prototype target. Two candidates, decide after the Q1 spike:
      *(a)* adaptive precision over video on one known-good app — smaller,
      safer, proves the input thesis; *(b)* full projection of one
      high-structure app — bigger, riskier, and the only one that produces
      a result no existing client could imitate.
- [ ] Try to find someone who worked on Citrix Mobility Pack / HDX Mobile,
      **or on hopTo MAX / GraphOn GO-Global**. The "why it faded" analysis
      in `docs/native-projection.md` is reasoned rather than sourced, and
      getting it wrong would mean repeating it. Two failed attempts is
      enough of a pattern that this moves up the priority list.
- [ ] **Find hopTo MAX technical documentation from 2015–2016.** Whether
      MAX needed per-app work is currently inferred from the existence of a
      separate MAX-IE product, not from any direct statement — and that
      inference is load-bearing for the "plan for manifests" conclusion.
      Old developer docs, manuals, or conference talks would settle it.
- [ ] **Hands-on mobile comparison has no substitute.** Searched for a
      video walkthrough comparing these clients on a phone; what exists is
      listicles, single-product reviews and sponsored content. Nobody has
      published a rigorous side-by-side of the *mobile input experience* —
      which is mildly encouraging about the gap, and means the only way to
      get this data is to collect it.
- [ ] Check whether a *screen-reader-driven* proof of concept is possible
      as a shortcut: existing screen readers already consume the tree
      cross-platform, so their extraction layer may be borrowable evidence
      that full-window trees are cheap enough to maintain.

---

## Log

### 2026-08-15 — Is there an existing accessibility survey? Sort of, and it's better than a survey
Question raised: does a survey of Windows app accessibility already exist,
so Step 0 doesn't have to be done from scratch? Written up as
[`docs/accessibility-coverage.md`](docs/accessibility-coverage.md).

**No published quantitative survey exists.** The web has WebAIM's annual
million-homepage census; the desktop has no equivalent. But the search
turned up something more useful:

**NVDA's `source/appModules/` is the de facto survey** — ~78 hand-written
per-application modules, each existing because a specific app needed
specific workarounds. Maintained by people whose daily computing depends
on its accuracy. Two consequences:

1. It's a **map** of which Windows apps don't just work, and
2. every module is a **borrowable head start** on our manifest for that
   app — someone already diagnosed what its tree gets wrong.

`taskmgr` and `mmc` (Services, Event Viewer) both have modules: they
needed work, and the work exists and is readable.

**This is a third independent convergence on "per-app work is required"**
(after Citrix and hopTo), and the strongest of the three — NVDA is free,
mature, and has every incentive to prefer a general solution. Conclusion 9
upgraded from working assumption to settled.

**Two findings that move the spec:**

- **Terminals are better than feared.** Built-in consoles expose content
  via UIA, and **Windows Terminal emits UIA notifications carrying new
  text as it's written** — a push event stream of output. Better than the
  spec assumed; no polling needed. Risk narrows to third-party terminals
  (PuTTY, mintty, SecureCRT, Tera Term all need per-app handling) and
  custom-drawn dashboards.
- **Tree-only is not viable, and that's now well-evidenced.** The agent
  benchmark world (OSWorld, WindowsAgentArena, WindowsWorld, UI-CUBE)
  independently pairs a11y trees with pixel detectors, having found trees
  "often incomplete or insufficient for visually dense professional
  interfaces." One good framing from that space: tree vs. screenshot is
  **"a router, not a binary choice."** The pixel escape hatch is core
  architecture, not a safety valve.

Net: **Step 0 survives but gets narrower and better-informed** — check
NVDA's appModules first, expect built-in consoles to pass, test scrollback
specifically, and sort targets into standard-controls vs. custom-drawn.

### 2026-08-15 — Scope fixed; v1 spec written
Three inputs settled the shape of this (D6–D9). Written up as
[`docs/spec-v1.md`](docs/spec-v1.md); options and their trade-offs in
[`docs/options.md`](docs/options.md).

**Use case: "check/fix something running."** This is more clarifying than
it first looks. It's a *glance-and-intervene* workflow, not a
work-from-your-phone one, and it happens to be the exact case where the
projection approach's two structural advantages stop being theoretical:

- **Cold-open time dominates.** A 20-second session is mostly connecting
  and orienting. Video remoting must establish a stream before showing
  anything; a tree can render instantly. This became the headline success
  metric — *time from picking up the phone to knowing the state* — chosen
  specifically because it's where video is structurally weak.
- **Bad connectivity is definitional.** You're away from your desk. The
  kilobytes-vs-megabits difference is felt, not theoretical.

**Platform: Android + Windows.** Quietly the most important consequence:
**the macOS blocking unknown stops blocking.** UIA has a real whole-tree
read. The spike drops from go/no-go gate to confidence check, and macOS
becomes a "does it generalise" question for later.

**New risk, now the most likely killer:** the apps involved in monitoring
things — terminals, consoles, custom dashboards, Electron — are plausibly
the *worst* accessibility citizens. Named as §9 of the spec, with **Step 0**
as the response: point Accessibility Insights at the real target apps and
look. Hours, no code, validates or kills the plan. This displaced the
throughput spike as the true first step — knowing whether the tree contains
anything useful comes before knowing how fast you can read it.

**Purpose was "all four."** Not a dodge — the sequence serves all of them
because of its order. Step 0 answers the curiosity for an afternoon;
steps 2–3 produce a usable tool; the result demos itself; and L2 remains
the commercial path on the same host agent. Each step is cheap enough to
abandon, and the expensive commitments come last.

Also recorded honestly in the spec: if Step 0 shows the target apps expose
nothing useful, **option E (a purpose-built monitoring companion) is the
correct answer** and this should be abandoned rather than forced. `jobwatch`
already proves that path is available.

### 2026-08-15 — Second prior attempt found: hopTo MAX (2015)
Went looking for a video walkthrough comparing these clients side by side.
Didn't find one worth watching — but the search surfaced **hopTo Work
"MAX" (Mobile App eXperience)**, a 2015 product pitching native projection
almost word for word: transform existing Windows applications into
touch-friendly mobile apps *without modifying the app*.

So the idea now has **two** prior attempts, not one — Citrix (2011, ~L2)
and hopTo (2015, ~L3/L4) — both out of the enterprise app-virtualisation
world (hopTo was formerly GraphOn, of GO-Global), and both faded.

The sharpest detail: hopTo later announced **MAX-IE**, "the first native
mobile user experience for Internet Explorer." A general-purpose transform
doesn't need a per-application press release. That points to MAX needing
real per-app work — which independently corroborates the salience problem
and converts "hand-authored manifests" from a grubby shortcut into the
approach that has the most evidence behind it (new Conclusion 9).

Caveat recorded in the doc: this is an *inference* from the existence of
MAX-IE, not a sourced claim, and it's load-bearing. Added a task to find
hopTo's actual 2015–16 technical docs.

Net effect on confidence: **mildly down on novelty, up on feasibility.**
Two companies built versions of this, so the mechanism works; both reached
users only by way of an enterprise stack that had to be purchased and
deployed, in an era with poor accessibility trees, weak phones, no vision
model fallback, and no real appetite for working from a phone. Every one
of those conditions has changed. That's a better position than "nobody has
ever tried it", which usually means it doesn't work.

### 2026-08-15 — Native projection thread opened
From the conversation: *"showing desktop apps that are open on the mobile
screen in a way that makes it look and behave more mobile-like... almost
like a re-rendering of a live elsewhere-existing session on a PC."*

Written up as [`docs/native-projection.md`](docs/native-projection.md).
The significant realisation is that **this is not a second idea** — it
runs on the identical host-side accessibility-tree agent as the input
thesis. Streaming the tree to solve gestures and streaming the tree to
re-render the UI are the same pipeline with different consumers. That
consolidates the project into one bet instead of two (D4, D5).

Structured it as a fidelity ladder — L0 pixel mirror (everything today),
L1 assisted pixels (the original thesis), L2 hybrid chrome, L3 native
projection, L4 reflowed projection — and concluded these are **modes, not
stages**: canvas apps belong at L0 permanently, structure-heavy apps at
L4, and the client should switch per window.

Prior art turned up the important find: **Citrix shipped L2 in 2011** and
it didn't take. Reasons look non-technical and mostly fixable now.

Two framings worth keeping because they compress the pitch:
- *A screen reader for touch.* Screen readers already re-render a GUI into
  a wholly different modality from the tree alone — proof the data is
  sufficient, plus a ready-made predictor of which apps will work.
- *Responsive design for native desktop apps*, with the accessibility tree
  playing the role HTML plays on the web.

Sleeper advantage noticed: projection sends tree deltas, not video —
plausibly ~1/100 the bandwidth of a stream. That benefit survives even if
the interaction quality only ends up *comparable* to a good video client,
which makes it the most robust argument in the file.

New hard problem identified: **salience** (Open Question 6). The tree
never says what matters, and reflow requires knowing.

### 2026-08-15 — Landscape research, first pass
Researched and wrote `docs/landscape.md`: eleven tools compared across
transport/performance, mobile input model, and commercial shape, plus the
host-OS injection constraint, the iPadOS reference implementation, the
accessibility-API bridge, and prior art.

Findings that mattered most, in order:
1. Windows RDP does real touch injection (MS-RDPEI) — premise corrected.
2. macOS/Linux have no touch injection path — a permanent structural fact.
3. Direct touch doesn't fix the interaction problem even where available.
4. iPadOS's Adaptive Precision is the proof-of-concept, and it depends on
   semantic UI knowledge.
5. Accessibility APIs already hold that knowledge on all three OSes, and
   the AI-agent world is building tooling over them for its own reasons.
6. Moonlight's touch support is an *open feature request*, not a feature —
   the best transport in the business has no touch story at all.

Chain of reasoning: (1)+(3) says the mechanical path is exhausted; (4)
says a semantic path works; (6) says the accessibility bridge is
available; (2) says the semantic path is the only one that can ever be
cross-platform. That's the thesis.

### 2026-08-15 — Project created
Initial premise written to `README.md`. Framed around the gap between
"remote viewing" and "remote *driving*", with the mobile input model as
the unexplored side.
