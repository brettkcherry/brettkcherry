# Landscape: Remote Desktop Clients on Mobile

*Last updated: 2026-08-15 · Status: first pass, researched*

A side-by-side of what exists, how each tool actually behaves on a phone,
and where the shared ceiling is. The focus is deliberately narrow: **the
mobile input model**. Codec quality and NAT traversal are covered only
enough to establish that they are not where the remaining problem lives.

---

## 1. How to read this

There are three architectural families, and they fail on mobile for
different reasons:

| Family | Examples | Core idea | Mobile weakness |
|---|---|---|---|
| **Desktop remoting** | RDP, VNC, Chrome Remote Desktop, TeamViewer, AnyDesk, Splashtop, NoMachine, RustDesk | Remote the whole desktop session; general-purpose, support-oriented | Input model is an afterthought; built for a mouse |
| **Game streaming** | Parsec, Moonlight/Sunshine, Steam Link | Minimize glass-to-glass latency at all costs | Latency solved, but input assumes gamepad or KB+M — touch is an open feature request |
| **OS-native continuity** | Apple Sidecar / Universal Control, Samsung DeX | First-party, deep OS integration | Locked to one vendor's ecosystem; not remote access in the WAN sense |

Nobody occupies the intersection: game-streaming-grade transport +
desktop-remoting generality + an input model actually designed for touch.

---

## 2. Comparison — transport and performance

| Tool | Protocol / transport | Codec | Typical glass-to-glass | Self-hostable | Open source |
|---|---|---|---|---|---|
| **Chrome Remote Desktop** | WebRTC over Google infra | VP8/VP9/H.264 | Not published; noticeably soft over cellular | No | No |
| **Microsoft RDP / Windows App** | RDP over TCP+UDP | RemoteFX / AVC444 (H.264) | ~30–100 ms; 2–3× slower than Parsec/Moonlight on the same hardware | Yes (own host) | Protocol documented; clients no |
| **TeamViewer** | Proprietary, relay-assisted | Proprietary | Not published; tuned for reliability over latency | Partially (on-prem tiers) | No |
| **AnyDesk** | Proprietary ("DeskRT") | Proprietary | Not published; generally quicker-feeling than TeamViewer | Partially (on-prem) | No |
| **Splashtop** | Proprietary | H.264, 4:4:4 chroma option | Not published; 4K + multi-monitor focus | Partially | No |
| **NoMachine** | NX | Proprietary | 60 fps claimed; notably resilient on high-latency links | Yes | No (free tier) |
| **Parsec** | Proprietary UDP | H.264/HEVC/AV1, hardware encode | **~8 ms encode; ~11–13 ms wired LAN**; ~20–60 ms typical broadband | No (host is local) | No |
| **Moonlight + Sunshine** | GameStream-derived, UDP | H.264/HEVC/AV1, hardware encode | Comparable to Parsec; best out-of-the-box open-source option | Yes | **Yes** |
| **Jump Desktop (Fluid)** | Proprietary "Fluid" | Proprietary | Claims 60 fps at ~1/10 the bandwidth of RDP/VNC | Yes (own host) | No |
| **VNC (RFB) variants** | RFB over TCP | Raw/Tight/ZRLE | Worst of the group; frame-diff based | Yes | Mostly yes |
| **RustDesk** | Proprietary over own relay | VP8/VP9/AV1 | Decent; self-host relay is the selling point | **Yes** | **Yes** |

**Reading of this table:** the performance column is effectively solved.
Parsec's ~11–13 ms wired end-to-end is below the threshold where humans
perceive input lag, and Moonlight matches it with an open-source stack you
can self-host for free. Any new work that positions itself on latency is
competing for scraps against a solved problem. RDP's 30–100 ms is the
outlier, and it is the one most people actually use from a phone — which
is a distribution fact, not a technical one.

---

## 3. Comparison — the mobile input model (the part that matters)

Every client picks from the same two primitives, and the interesting
detail is *which* it offers, which is default, and whether the host OS
even permits the better one.

| Tool | Pointer-relative mode | Direct-touch mode | Gesture vocabulary on mobile | Default |
|---|---|---|---|---|
| **Chrome Remote Desktop** | Yes ("Trackpad mode") | **Only when the host is Windows** | Swipe = move · tap = click · 2-finger tap = right-click · 3-finger tap = middle-click · 2-finger swipe = scroll · pinch = zoom · press-hold-then-drag = drag | Trackpad |
| **Windows App (RDP)** | Yes ("Mouse Pointer mode") | **Yes — real multi-touch, up to 10 points**, full Windows gesture set, SHIFT/ALT modifiers can accompany gestures | Richest of any client, because Windows accepts injected touch natively | Mouse Pointer (users repeatedly ask how to change this; it is awkward on Android) |
| **Jump Desktop** | Yes | Partial | Best-regarded touch handling of the third-party clients: multi-finger gestures, physical trackpad support (Magic Keyboard), Bluetooth controller support. Heavily iPad-optimized | Configurable |
| **TeamViewer** | Yes | No | Standard set: tap, 2-finger right-click, pinch zoom, 2-finger scroll | Pointer |
| **AnyDesk** | Yes | No | On-screen touchpad + keyboard panel | Pointer |
| **Splashtop** | Yes | Limited | Standard set | Pointer |
| **NoMachine** | Yes | No | Standard set | Pointer |
| **Parsec** | Yes | No | Touch is a second-class path; built for controller / KB+M | Pointer |
| **Moonlight** | Yes | **No — open feature request** (`moonlight-ios#305`, `#644`, `moonlight-android#672`) | Touch is explicitly *not* solved; Android users have reported ~100–120 ms mouse latency (`moonlight-android#1245`) | Pointer |
| **VNC variants** | Yes | No | Weakest of the group | Pointer |
| **RustDesk** | Yes | Partial | Mobile→desktop works; desktop→iOS control is impossible (see §4) | Pointer |

---

## 4. The structural constraint nobody talks about

**Direct touch is gated by the host OS, not by client ambition.**

- **Windows can accept injected touch.** RDP carries real multi-touch
  frames over a dedicated protocol extension (**MS-RDPEI**, the Input
  Virtual Channel Extension): touch and pen frames are captured on the
  client, encoded, sent over a dynamic virtual channel, and *injected
  into the remote session* as genuine touch events. This is why the
  Windows App exposes up to 10 simultaneous touch points, and why Chrome
  Remote Desktop's touch input modes light up only when the remote
  machine runs Windows.
- **macOS and Linux have no equivalent public path.** There is no
  supported synthetic multi-touch injection API on either. This is the
  actual reason CRD greys out touch mode for Mac and Linux hosts — not
  laziness.
- **Even on Windows it is patchy.** `xrdp` has only recently had MS-RDPEI
  support proposed (issue #3092 / PR #3093), and Apache Guacamole's RDPEI
  support is still an open ticket (GUACAMOLE-1204). The capability exists
  in the protocol but is thinly implemented outside Microsoft's own stack.
- **iOS forbids it outright in the other direction.** iOS restricts
  background execution, screen recording, and synthetic input injection,
  which is why no third party offers true remote *control* of an iPhone —
  only viewing. Worth knowing if the idea ever grows a "control my phone
  from my desktop" ambition.

### Why this matters more than it first appears

The original premise for this project was "everyone just emulates a mouse."
That is **too strong** — Windows RDP genuinely injects real touch. But the
correction makes the opportunity *better*, not worse, for two reasons:

1. **Direct touch does not actually fix the problem.** Injecting a
   faithful touch event into a Win32 application designed for a precise
   pointer with hover states produces a faithful *failure*: the touch
   targets are still 16 px, the hover affordances still unreachable, the
   right-click menus still tuned for a cursor. Windows 8 was designed for
   touch; the software people actually run on Windows mostly was not.
   Fidelity of *input transport* is not fidelity of *interaction*.
2. **Two-thirds of the desktop market can never have it.** macOS and
   Linux hosts are permanently locked out of the direct-touch path. Any
   approach that depends on OS-level touch injection is a Windows-only
   approach forever.

So the ceiling is real and it is shared: **every client on this list, in
both modes, is translating touch into an input vocabulary the remote UI
was not designed to receive — with zero knowledge of what is on screen.**

---

## 5. The reference implementation nobody has copied

Apple solved a structurally identical problem in iPadOS 13.4 and it is
worth studying closely, because it is the closest thing to a proof that
the remaining problem is tractable.

The problem Apple faced: let an imprecise input device (a finger on a
trackpad) drive a UI without demanding pixel accuracy. Their answer:

- **Adaptive Precision** — the pointer changes shape to match the
  precision the interface actually requires, morphing from a small circle
  (pixel-level) into the shape of the button it is over (button-level).
- **Magnetic snapping** — when flicked, the system examines the pointer's
  *trajectory*, finds the most likely target in that direction, and pulls
  the pointer to the element's centre on lift-off.
- **Content-aware morphing** — over text the pointer becomes a beam and
  snaps to lines; over a control it slides *behind* the label so it never
  occludes what you are aiming at.
- **Contrast adaptation** — the pointer inverts against its background.

**Apple can do this only because iPadOS knows the semantic structure of
the UI underneath the pointer.** Apps declare their pointer regions; the
system knows where the buttons are, which region is text, and what counts
as a snappable target.

**A remote desktop client has none of that.** It receives a rectangle of
pixels. It cannot snap to a button because it does not know a button is
there. Every single item in §3's gesture column is a gesture defined in
terms of *screen coordinates*, because coordinates are all the client has.

That gap — between "I have pixels" and "I know what is under the finger" —
is the unexploited seam in this entire landscape.

---

## 6. The bridge that already exists

Every desktop OS already exposes exactly the semantic tree that would
close the gap, via its accessibility stack:

| OS | API | Shape | Practical caveats |
|---|---|---|---|
| Windows | **UI Automation (UIA)** | Tree rooted at the desktop; windows contain menus, buttons, edit fields, lists, documents | Best-structured of the three |
| macOS | **AXUIElement** | Tree of elements with attributes | **No API to read the whole tree** — attributes must be read individually, which is a real performance problem for anything realtime |
| Linux | **AT-SPI2** | Tree with a strong role enum; action names are untyped strings ("click", "press") by convention | Middle ground; convention-dependent |

Cross-platform wrappers over all three already exist (`xa11y` offers a
Playwright-style unified API), and the AI agent world is actively pushing
this direction — e.g. the LUMOS work on a semantic OS layer for
accessibility-grounded agents (arXiv, 2026). The tooling is arriving for
reasons unrelated to remote desktop.

**The synthesis:** a desktop-side agent that streams the accessibility
tree alongside the video would give a mobile client the same semantic
knowledge iPadOS has locally — and therefore the ability to do Apple-grade
adaptive precision, magnetic snapping, and text-aware selection over a
remote session, on **all three host operating systems**, without needing
any OS-level touch injection at all.

Nobody on the list in §3 does this.

---

## 7. Prior art — read before building

Searching turned up meaningful patent activity. None of it appears to be
shipping in a product, but it needs a proper read before serious work:

| Patent | Relevance |
|---|---|
| **US 7,676,549** — Techniques for providing accessibility options in remote terminal sessions | Directly on point: server-side generation of a node tree representing UI display elements, sent to a remote session |
| **US 9,904,461 B1** — Method and system for remote text selection using a touchscreen device | Directly targets the text-selection pain point below |
| **US 11,256,528 / US 12,210,888** — Individual application window streaming suitable for remote desktop applications | Directly targets the "stream one window, swipe between windows" navigation idea |
| **US 10,852,913** — Remote hover touch system and method | The missing-hover-state problem |
| **US 6,031,531 / US 6,664,989** — Cursor snapping to targets (accessibility origin) | Old and broad; snapping itself is well-trodden |

Cursor snapping as a bare idea is decades old and originates in
accessibility research. The differentiator would have to be the
*combination* — realtime semantic tree over a streaming channel, driving a
touch-native gesture layer — not snapping per se.

---

## 8. Cross-cutting gaps, in rough order of how badly they hurt

1. **No semantic awareness.** §5/§6. The big one.
2. **Text entry is genuinely broken.** Phone keyboard autocorrect fights
   the remote application, IME state desynchronises, and desktop keyboard
   shortcuts (Cmd+Tab, Ctrl+Shift+Esc, F-keys) have no natural expression
   on a phone. Every client bolts on a modifier-key toolbar; none of them
   feel good. Note that the Windows App can at least send SHIFT/ALT
   *alongside* touch gestures, which is the most sophisticated handling
   found. There is a whole category of small "remote keyboard" apps on the
   App Store, which is a market signal that the built-in handling is
   inadequate.
3. **Text selection specifically.** Dragging a selection handle through a
   document via relative trackpad emulation is the single most miserable
   common task. Already patented (US 9,904,461) — check it.
4. **No spatial model for a small screen.** A 27" desktop on a 6" phone is
   a discoverability problem before it is an input problem: where is the
   focused window, what is behind what. Every client's answer is
   pan-and-zoom on a shrunk desktop. Mobile OSes solved window navigation
   a decade ago and none of that vocabulary is borrowed.
5. **Default mode is the wrong one.** RDP defaults to Mouse Pointer even
   on touch devices, and users go looking for how to change it. Small,
   but it means the better mode is discoverable only by the motivated.
6. **Cellular behaviour.** Most of these are tuned on LAN. Behaviour on a
   lossy mobile network under handoff between cells is under-addressed
   outside the game-streaming pair.

---

## 9. Commercial shape

| Tool | Price point |
|---|---|
| Chrome Remote Desktop | Free |
| Moonlight / Sunshine | Free, open source |
| RustDesk | Free, open source; paid self-host tiers |
| RemotePC | ~$1.84/mo — floor of the market |
| Splashtop | $6 / $8.25 / $13 per month by tier |
| Parsec | Free tier; ~$9.99/mo for Warp |
| Jump Desktop | One-time purchase — notable outlier, and its users cite this approvingly |
| AnyDesk | ~$14.90–28.90/mo (Solo), $49.90+ Standard |
| TeamViewer | $24.90/mo entry; real median spend reported around $10.4k/yr with add-ons |

Two things stand out. The **free tier is strong** (CRD, Moonlight,
RustDesk), so a paid product must be clearly better at something, not
merely competent. And the market is **priced for IT support seats**, not
for individuals who want to work from a phone — TeamViewer and AnyDesk
price like enterprise support tooling because that is what they are. Jump
Desktop's one-time fee and its 4.5★/1,600+ rating suggest an underserved
prosumer segment that will pay once for a tool that respects them.

---

## 10. Where this leaves the opportunity

The premise holds, with one correction: it is not that everyone emulates a
mouse (Windows RDP does not), it is that **everyone operates on pixels and
coordinates with no model of what is on the screen** — and that ceiling is
identical whether they emulate a pointer or inject real touch.

The seam:

> Stream the host's accessibility tree alongside the video, and use it to
> drive a touch-native input layer on the phone — bringing iPadOS-grade
> adaptive precision and magnetic snapping to a remote desktop session,
> on Windows, macOS and Linux hosts alike.

Supporting arguments:

- The transport half is a solved, commoditised problem you can build on
  (Moonlight/Sunshine is open source and already at the latency frontier).
- The semantic half has tooling arriving from the AI-agent world for
  unrelated reasons.
- It is the only path to touch fidelity on macOS and Linux hosts at all,
  since touch injection will never exist there.
- The best-loved existing client (Jump Desktop) earned that position
  purely on input-handling craft, without any semantic layer — which
  suggests input quality is what this audience actually rewards.

Known risks, honestly:

- macOS's AXUIElement has no whole-tree read — per-attribute reads may be
  too slow to drive a realtime input layer. **This is the first thing to
  prototype**, because if it fails, the cross-platform argument collapses
  and the idea shrinks to Windows-only.
- Accessibility trees are unreliable in exactly the apps people care
  about: Electron apps, custom-rendered editors, games, remote sessions
  inside remote sessions. Needs a graceful degradation story to pure
  coordinates.
- The accessibility permission prompt is a real install-friction cost on
  macOS especially.
- Prior art in §7 is close enough to need a proper read.

---

## Sources

- [Chrome Remote Desktop — Android help](https://support.google.com/chrome/answer/1649523?hl=en&co=GENIE.Platform%3DAndroid) · [iPhone & iPad help](https://support.google.com/chromebook/answer/1649523?hl=en&co=GENIE.Platform%3DiOS) · [trackpad mode thread](https://support.google.com/chrome/thread/211638446/chrome-on-android-remote-desktop-beta-mouse-trackpad-mode-switch?hl=en) · [limitations review](https://www.anyviewer.com/how-to/chrome-remote-desktop-limitations-2578.html)
- [Windows App — keyboard, mouse, touch and pen](https://learn.microsoft.com/en-us/windows-app/input-keyboard-mouse-touch-pen) · [gesture list for touch and mouse pointer modes](https://techcommunity.microsoft.com/t5/security-compliance-and-identity/gesture-list-for-the-touch-and-mouse-pointer-input-modes-for-the/ba-p/248596) · [iOS/iPadOS client features](https://learn.microsoft.com/en-us/previous-versions/remote-desktop-client/client-features-ios-ipados) · [default mouse mode on Android](https://learn.microsoft.com/answers/questions/64204/is-there-anyway-to-make-the-android-rd-client-auto.html)
- [MS-RDPEI: Input Virtual Channel Extension](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpei/8ef4524d-6d89-403b-b604-cba9018fbe5c) · [xrdp #3092](https://github.com/neutrinolabs/xrdp/issues/3092) · [xrdp PR #3093](https://github.com/neutrinolabs/xrdp/pull/3093) · [GUACAMOLE-1204](https://issues.apache.org/jira/browse/GUACAMOLE-1204)
- [Jump Desktop — Fluid Remote Desktop](https://support.jumpdesktop.com/hc/en-us/articles/216423983) · [App Store listing](https://apps.apple.com/us/app/jump-desktop-rdp-vnc-fluid/id364876095) · [Grokipedia entry](https://grokipedia.com/page/Jump_Desktop)
- [moonlight-ios #305 (touch mode request)](https://github.com/moonlight-stream/moonlight-ios/issues/305) · [moonlight-ios #644 (native touchscreen support)](https://github.com/moonlight-stream/moonlight-ios/issues/644) · [moonlight-android #672](https://github.com/moonlight-stream/moonlight-android/issues/672) · [moonlight-android #1245 (mouse latency)](https://github.com/moonlight-stream/moonlight-android/issues/1245)
- [Moonlight vs Parsec vs RDP, 2026](https://superrendersfarm.com/article/moonlight-parsec-rdp-remote-desktop-gpu-rendering-2026) · [Parsec vs Moonlight vs Steam Link, tested](https://tech-insider.org/parsec-vs-moonlight-vs-steam-link-2026/) · [Parsec overview](https://digi-tools.info/articles/parsec-review)
- [RustDesk — Android & iOS remote control: what works](https://rustdesk.com/blog/rustdesk-remote-control-android-ios/)
- [Design for the iPadOS pointer — WWDC20 s10640](https://developer.apple.com/videos/play/wwdc2020/10640/) · [Build for the iPadOS pointer — WWDC20 s10093](https://developer.apple.com/videos/play/wwdc2020/10093/) · [How Apple reinvented the cursor for iPad](https://techcrunch.com/2020/05/06/how-apple-reinvented-the-cursor-for-ipad) · [Pointer design in iPadOS](https://medium.com/@ricardo370902/pointer-design-in-ipados-20e5888fe6a8)
- [Cross-platform desktop automation through accessibility APIs](https://crowecawcaw.github.io/general/2026/05/30/accessibility-for-computer-use.html) · [xa11y](https://xa11y.dev/) · [LUMOS: a semantic OS layer for accessibility-grounded AI agents](https://arxiv.org/pdf/2606.30697) · [MSAA vs UI Automation](https://learn.microsoft.com/en-us/windows/win32/winauto/microsoft-active-accessibility-and-ui-automation-compared)
- Patents: [US 7,676,549](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7676549) · [US 9,904,461 B1](https://patents.google.com/patent/US9904461) · [US 11,256,528](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11256528) · [US 12,210,888](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12210888) · [US 10,852,913](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10852913) · [US 6,031,531](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6031531)
- Pricing: [Splashtop pricing 2026](https://costbench.com/software/remote-desktop/splashtop/) · [Splashtop vs TeamViewer](https://sobrii.io/blog/splashtop-vs-teamviewer) · [remote desktop comparison 2026](https://sobrii.io/blog/remote-desktop-comparison)

### Confidence notes

- **High confidence:** Windows/RDP touch behaviour and MS-RDPEI mechanics;
  CRD's gesture list and its Windows-only touch restriction; Parsec and
  RDP latency figures; iPadOS pointer design; accessibility API shapes and
  the macOS whole-tree limitation.
- **Medium:** Jump Desktop Fluid specifics — the vendor support page was
  unreachable from this environment, so its claims (60 fps, 1/10
  bandwidth) come from secondary sources and should be verified.
  Same for RustDesk's mobile specifics.
- **Low / unverified:** TeamViewer, AnyDesk, Splashtop and NoMachine
  gesture vocabularies are described from general sources rather than
  primary documentation; latency for the proprietary tools is unpublished
  throughout. **These need hands-on testing, not more searching** — see
  the open task in `../NOTES.md`.
