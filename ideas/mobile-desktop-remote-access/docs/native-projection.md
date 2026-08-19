# Native Projection

*Re-rendering a live desktop session as a mobile-native UI, rather than
streaming a picture of it.*

*Last updated: 2026-08-15 · Status: direction under exploration*

---

## The idea

Today's remote desktop is a **mirror**: the phone shows a picture of the
desktop, and the picture is the product. Everything in
[`landscape.md`](landscape.md) works this way.

The alternative is a **projection**: the desktop session keeps running
where it is, but the phone *reconstructs* its interface using native
mobile widgets, laid out for a phone. A Windows menu bar arrives as a
mobile sheet. A modal dialog arrives as a native alert. A three-pane
layout arrives as a navigation stack you swipe through. Nothing is
scaled down, because nothing is a picture.

The desktop app doesn't know or care. It is still running on the desktop,
still rendering to its own display, still saving to its own disk. The
phone is showing a *different view of the same session* — the way a
responsive website shows a different layout of the same page.

## Why this belongs in this project

It looks like a second idea. It isn't — it's the same bet, cashed out
further.

The [landscape](landscape.md) concluded that the missing ingredient is a
live **semantic model of the remote UI**, streamed from the host's
accessibility API alongside (or instead of) the video. That model was
proposed to solve input: knowing a button is under the finger so the
client can snap to it, iPadOS-style.

But once the phone holds a live semantic model of the remote UI, **input
assistance is the least it can do with it.** The same data structure that
tells you "there is a button here" tells you "there is a button", full
stop — which is everything you need to draw a native mobile button
instead.

> **One pipeline, four products.** Stream the tree once, and you can build
> anywhere on the ladder below without changing the foundation.

This matters for how the project should be scoped: the host-side tree
agent isn't a feature, it's the platform. Everything else is a rendering
decision made on the phone.

---

## The fidelity ladder

| Level | What the phone shows | Source of truth | Bandwidth | Who does this |
|---|---|---|---|---|
| **L0 — Pixel mirror** | Video of the desktop, touch mapped to coordinates | Video | High (H.264 stream) | Everything shipping today |
| **L1 — Assisted pixels** | Same video, but the tree silently informs gestures: snapping, adaptive precision, text-aware selection | Video | High + a trickle | **Nobody** — the original thesis |
| **L2 — Hybrid chrome** | Video for the content area; native mobile rendering of *chrome*: menus, dialogs, file pickers, comboboxes | Video for content, tree for chrome | High + a trickle | **Citrix, in 2011** (see prior art) |
| **L3 — Native projection** | The whole UI reconstructed from native widgets, in the desktop's own layout | Tree | **Very low** (tree deltas) | Nobody |
| **L4 — Reflowed projection** | Reconstructed *and re-laid-out for a phone* — panes become stacks, toolbars become sheets | Tree + a layout engine | **Very low** | Nobody |

L3 and L4 are worth separating. L3 is a straight widget-for-widget
translation: real native controls, but still arranged like a desktop, so
still cramped on a phone. **L4 is the one that actually answers "make it
behave mobile-like"** — it requires deciding what to promote, what to
bury, and what to drop, which is a design and ranking problem rather than
a translation problem. See "the salience problem" below.

The honest framing is that these are **modes, not a progression**. A
photo editor or a 3D viewport is a canvas — the tree says "there is a
canvas here" and nothing more useful, so it should stay at L0/L1 forever.
A file manager, a settings window, a mail client or a form-heavy line-of-
business app is almost entirely structure, and should be L4. **The client
should pick a mode per window**, and switching should be a visible,
one-tap thing rather than a setting.

---

## Three framings that make the case

### 1. This is a screen reader for touch

A screen reader already does the hard version of this. It takes the
accessibility tree and re-renders a graphical interface into a completely
different interaction modality — linear speech output and keyboard
navigation — with no pixels involved at all. People run entire careers
through that transform.

That is existence proof that **the tree carries enough information to
reconstruct usable interaction from scratch.** We would be building the
same transform with a different target: touch instead of audio.

It also tells you, for free, exactly which applications will work. If an
app is usable with a screen reader, it will project. If it isn't, it
won't — and that maps to a large, well-documented, decades-old body of
knowledge about which apps those are.

### 2. This is DeX in reverse

Samsung DeX takes mobile apps and re-renders them into a desktop idiom —
resizable windows, a taskbar, pointer semantics. It ships, people use it,
and nobody finds the concept strange.

This is the same transform run the other way. The direction is harder
(desktop UIs are richer and less constrained than mobile ones), but the
premise — that an app's interface can be re-expressed in a different
form factor's idiom while the app itself is unchanged — is established.

### 3. This is responsive design, for native desktop apps

The web solved "one application, wildly different screen sizes" twenty
years ago, with reflow: same content and semantics, different layout per
viewport. Native desktop applications never got that, because until
recently there was no reason to want it.

The reason the web could do it is that HTML is *semantic* — the browser
knows what a heading and a list and a form field are, so it can re-lay
them out. Desktop apps have exactly one semantic description of
themselves, and it's the accessibility tree.

**L4 is responsive design, applied to Win32 and Cocoa and GTK, using the
accessibility tree as the markup.**

---

## Prior art — and a cautionary tale

**This has been attempted twice, by two different companies, and both
attempts faded.** That is the single most important thing to know before
starting, and neither failure looks primarily technical.

### Attempt 1 — Citrix Mobility Pack (2011), roughly L2

The XenApp 6.5 Mobility Pack included
"Native Device Experience": Windows dialogs, menus and comboboxes hosted
on XenApp were automatically rendered using the mobile device's *own*
native controls rather than being drawn as Windows controls and streamed
as pixels. The stated design principle was to use the local device's
display mechanisms "rather than trying to do some trickery on the XenApp
server side." A companion Mobile Application SDK (50+ APIs) let ISVs
opt into richer mobile behaviour.

So the core mechanism is not speculative. It shipped, in production, to
enterprises, fifteen years ago.

Why it went nowhere:

- **Distribution.** It required a full XenApp/Citrix deployment. The
  addressable audience was enterprises that had already bought Citrix,
  not people with a laptop and a phone.
- **The rich half needed ISV adoption.** The automatic part covered
  standard Windows controls; anything beyond that required app vendors to
  code against Citrix's SDK. They didn't.
- **No fallback.** If a control wasn't a recognised standard control,
  nothing happened. Custom-drawn UI — which is most interesting software —
  simply didn't participate.
- **Nobody wanted it yet.** In 2011–2014 the idea of doing real work from
  a phone was not a thing people were trying to do. Phones were slower,
  screens were smaller, and the use case was "check something in an
  enterprise app", not "actually work."

### Attempt 2 — hopTo Work "MAX" (2015), roughly L3/L4

Closer to the full idea, and the pitch is almost word-for-word what this
document proposes: **MAX (Mobile App eXperience)** was marketed as
technology to "transform their existing Windows based applications into
touch-friendly, useable mobile apps, without the need for complex and
expensive modifications of the original app" — delivering "a rich user
interface to take full advantage of the device's native technologies."

That is L3/L4, described in 2015, with the no-app-modification constraint
stated explicitly.

hopTo was formerly GraphOn Corporation (renamed 2013), whose GO-Global
product was itself an application-publishing stack — so, like Citrix, this
came out of the app-virtualisation world rather than the consumer one.

**The tell is what they shipped next.** In late 2015 hopTo announced
**MAX-IE**, billed as "the first native mobile user experience for
Microsoft Internet Explorer." A general-purpose transform does not need a
per-application press release. Announcing a *specific* MAX for a *specific*
application strongly implies MAX required meaningful per-app work, and that
the generic path did not carry the full experience on its own.

**This independently confirms the salience problem below.** Two companies
tried, and the evidence suggests both ended up needing per-app effort for
anything beyond standard controls. That should be treated as the base rate,
not as something a better architecture obviously escapes. It also argues
that a per-app manifest strategy is not a shameful shortcut — it may be the
only thing that has ever actually worked, and the honest move is to plan
for it from the start rather than discovering it later.

### What's different now

Accessibility trees are vastly richer and more
widely populated (compliance pressure did that); cross-platform tree
tooling is being built by the AI-agent world for unrelated reasons
(`xa11y`, LUMOS); phones can render complex native UI without breaking a
sweat; people genuinely want to work from phones; and — the actually new
ingredient — **vision models can infer structure where the tree is
absent**, which is precisely the fallback neither earlier attempt had.

The distribution story is also inverted. Both prior attempts reached users
through an enterprise app-virtualisation stack that had to be bought and
deployed first. A modern equivalent installs a host agent on a machine
someone already owns, which is the difference between selling to IT
departments and selling to a person.

None of that guarantees a different outcome. It does mean the two failures
are evidence about the conditions of their era, not proof that the idea
itself cannot work.

### Other relevant prior art

- **RemoteApp / RAIL** (`MS-RDPERP`) and `seamlessrdp` already solve the
  window-level primitive: publish and stream a *single application window*
  rather than a whole desktop. Any L2+ approach needs this, and it exists
  in the protocol already. Third parties (e.g. Thinfinity) ship it to
  mobile today — as pixels.
- **X11 network transparency** is the ancestor of the whole idea, but it
  operates at the drawing-primitive level, which is the wrong altitude:
  it can tell you a rectangle was filled, not that a button exists.
- **Patents US 11,256,528 / US 12,210,888** cover individual application
  window streaming for remote desktop. Flagged in
  [`landscape.md` §7](landscape.md); needs a proper read.

---

## The hard problems

### The salience problem — the real one

The accessibility tree tells you **what** exists. It does not tell you
**what matters**. A desktop toolbar exposes thirty equally-weighted
buttons; a phone has room for maybe five. Nothing in UIA, AXUIElement or
AT-SPI2 tells you which five.

This is the central unsolved problem of L4, and it is not a plumbing
problem — it is a ranking problem. Candidate approaches, roughly in order
of how much I'd trust them:

1. **Observed usage.** Rank by what *this user* actually clicks in this
   app. Requires history, cold-starts badly, but is the most honest signal.
2. **Model-ranked, once, per app.** Ask a model to rank a given app's
   controls by importance offline, cache the result, ship it. Cheap at
   runtime, no per-interaction latency, and wrong in ways you can fix by
   hand.
3. **Per-app manifests.** Hand-authored layout hints for the top ~50
   desktop apps. Unglamorous, doesn't scale, works immediately, and is
   probably how a real product would actually launch.
4. **Pure heuristics** (menu depth, control type, position). Cheapest,
   and likely to feel arbitrary.

The Citrix lesson argues against anything requiring app-vendor
cooperation. Nobody is going to adopt an SDK for this.

**The hopTo lesson argues something sharper:** that per-app work may be
unavoidable regardless of architecture. Both prior attempts appear to have
converged on it — Citrix via an ISV SDK, hopTo via app-specific builds like
MAX-IE. If two companies independently landed there, the prior should be
that option 3 (hand-authored manifests) is the realistic path and options
1–2 are what make it *scale* later, not what get it working first. Plan
for a manifest, and treat automatic ranking as the thing that eventually
reduces the manifest's size.

### Round-trip feel

L0 has one loop: touch → wire → host → video frame back. L3/L4 has a
different one: tap native widget → wire → host performs action → tree
delta → re-render. There's no video, so there's nothing to hide a slow
update behind — a stale native widget looks *broken* in a way a stale
video frame looks merely laggy. Optimistic local updates are probably
mandatory, which means modelling what each action is expected to do, which
is a whole subsystem.

### The uncanny valley

A projection that is 90% faithful may be **worse** than an honest video,
because the user's mental model silently breaks. Video is legible about
what it is: you know you're looking at a remote screen, so you forgive it.
A native-looking control that doesn't do what a native control does is a
lie. This argues for making the mode switch explicit and obvious, and for
biasing toward showing less rather than guessing more.

### Bandwidth is the sleeper advantage

Worth stating plainly because it cuts the other way from every other risk:
**L3/L4 send tree deltas, not video.** Jump Desktop's headline claim is
~1/10 the bandwidth of RDP/VNC. A projection could plausibly be 1/100 —
kilobytes per interaction rather than a continuous megabit stream. On
cellular, on a train, on a bad hotel connection, that is not an
incremental improvement, it's a different category of thing. It's also the
one benefit that survives even if the interaction quality only ends up
*comparable* to a good video client.

### The dependency is unchanged

Everything here rests on the same foundation as L1: a host agent that can
read and stream the accessibility tree fast enough, on all three desktop
OSes. **macOS `AXUIElement`'s lack of a whole-tree read is still the
blocking unknown** — and it blocks harder here, because L3/L4 need the
*entire* window's structure continuously, not just a hit-test around the
finger. If that spike fails, L1 might survive on partial reads while
L3/L4 would not.

---

## What this changes about the project

1. **The host-side tree agent is the whole bet.** Both branches of the
   idea depend on it and nothing else does. It should be built and
   de-risked first, independent of any decision about rendering.
2. **The blocking spike gets more important, not less.** Same experiment
   (macOS tree read throughput), now gating two products instead of one —
   and with a higher bar, since projection needs full-window trees.
3. **There's a plausible narrow wedge here.** Rather than "project any
   desktop app", pick one high-structure, high-frequency, low-canvas
   target — a file manager, a mail client, a settings window, a form-heavy
   internal tool — and project *that* completely. It sidesteps the
   salience problem (a hand-authored manifest for one app is a day's work)
   and produces something demonstrably impossible with any existing
   client, which no amount of gesture polish on L1 ever will.
4. **L2 is the safest first shipping surface.** Native menus and dialogs
   over a normal video stream is Citrix's proven mechanism, is immediately
   and obviously better than the status quo (menus and dialogs are the
   worst part of touching a desktop app), degrades gracefully to plain
   video, and doesn't require solving salience at all.

---

## Sources

- [Citrix releases Mobility Pack and Mobile App SDK (2011)](https://www.citrix.com/blogs/2011/12/19/mobility-pack-and-mobile-app-sdk-v1-released/) · [Citrix HDX Mobile — what does it add?](https://blog.myvirtualvision.com/2014/06/30/citrix-hdx-mobile-options/) · [Citrix Mobile SDK for Windows Apps](https://developer-docs.citrix.com/mobile-sdk-for-windows-apps/en/latest/) · [XenApp 6.5 Mobility Pack](https://www.bujarra.com/citrix-xenapp-6-5-mobility-pack/?lang=en) · [Mobile experience policy settings](https://docs.citrix.com/en-us/xenapp-and-xendesktop/7-15-ltsr/policies/reference/ica-policy-settings/mobile-experience-policy-settings.html)
- hopTo / GraphOn: [hopTo Work 2.0 launches with MAX (2015)](https://www.prnewswire.com/news-releases/hopto-work-20-launches-with-mobile-app-experience-feature-set-and-delivers-on-android-300055032.html) · [hopTo announces MAX-IE](https://www.prnewswire.com/news-releases/hopto-announces-max-ie---the-first-native-mobile-user-experience-for-microsoft--internet-explorer-300202115.html) · [hopTo unveils mobile productivity application](https://www.planetanalog.com/hopto-inc-unveils-intuitive-mobile-productivity-application-offering-a-revolutionary-user-experience/) · [Crunchbase profile](https://www.crunchbase.com/organization/hopto) · [GO-Global upgrades (GraphOn subsidiary)](https://www.prnewswire.com/news-releases/hopto-incs-subsidiary-graphon-corporation-releases-upgrades-to-go-global-for-windows-300030608.html)
- [MS-RDPERP — Remote Programs Virtual Channel Extension](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdperp/3aa1de2c-6353-4cc8-b33a-8907ca386c67) · [rdesktop/seamlessrdp](https://github.com/rdesktop/seamlessrdp) · [RemoteApp and Desktop Connection](https://www.oreilly.com/library/view/windows-server-2012/9780133116007/ch25lev2sec13.html) · [Thinfinity RDP RemoteApp](https://blog.cybelesoft.com/publish-windows-application-to-the-web/)
- Accessibility-tree groundwork and patents: see [`landscape.md` §6–§7](landscape.md)

### Confidence notes

- **High:** that Citrix Mobility Pack shipped automatic native rendering of
  Windows dialogs/menus/comboboxes on mobile; that hopTo marketed MAX as an
  unmodified-app transform into touch-native mobile UI in 2015; that
  RemoteApp/RAIL provides window-level publishing in-protocol.
- **Medium:** the account of *why* both approaches faded — reasoned from
  distribution model and era, not from documented post-mortems. Worth
  testing against someone who worked in either ecosystem.
- **Medium-low, but load-bearing:** the inference that MAX required
  per-app work, drawn from the existence of a separate MAX-IE announcement
  rather than from any statement to that effect. It is the basis for the
  "plan for manifests" conclusion, so it deserves a proper check — hopTo's
  technical documentation from 2015–2016 would settle it.
- **Unknown:** everything about whether L3/L4 actually *feels* good. There
  is no way to find out except to build one and use it.
