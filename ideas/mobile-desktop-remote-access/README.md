# Mobile ↔ Desktop Remote Access

Exploring what's actually possible today — and what's still missing — in
interfacing a phone with a full desktop environment. The angle is the
mobile side specifically: not "can you technically see your desktop on
your phone" (solved, badly, a dozen times over) but "can touch input on a
5–7" screen feel like a first-class way to *drive* a desktop OS," the way
Chrome Remote Desktop, AnyDesk, and RDP clients currently don't.

## The itch

Every existing remote desktop client treats mobile as an afterthought: a
video stream of a pointer-and-keyboard UI, with a virtual trackpad bolted
on. That's a viewer, not an interface. Nobody has rethought the *input
model* for a hand holding a slab of glass driving a UI designed for a
mouse with pixel precision and hover states that don't exist on touch.

## Landscape (what exists now)

| Tool | Approach | Strengths | Where it breaks down on mobile |
|---|---|---|---|
| Chrome Remote Desktop | Browser-based VNC-ish, H.264 stream | Zero-install, cross-platform, free | Trackpad emulation only; no gesture vocabulary beyond tap-to-click; laggy on cellular |
| Microsoft Remote Desktop (RDP) | RDP protocol, native clients | Deep Windows integration, low latency on LAN | Same trackpad-emulation ceiling; UI clearly not touch-first |
| TeamViewer / AnyDesk | Proprietary streaming + codecs | Good NAT traversal, decent latency, file transfer | Optimized for support/access, not sustained productive use from a phone |
| Parsec / Moonlight | Game-streaming codecs (low-latency H.264/AV1) | Excellent latency and frame pacing — built for input-critical use | Built for controller/KB+M input, not touch semantics; no OS-aware gesture mapping |
| Jump Desktop (Fluid Remote Desktop) | Custom protocol, touch-first ambitions | Closest existing attempt at real touch gestures | Still maps to cursor abstraction underneath; not deeply OS-integrated |
| NoMachine / VNC variants | Established, self-hostable | Control, no vendor lock-in | Ancient input model, worst touch experience of the group |

The pattern: every client either (a) streams video and emulates a mouse
via touch, or (b) optimizes the codec/transport layer (which matters, but
is a solved problem relative to the input problem). **Nobody is solving
the input side as a first-class design problem.**

## What "high fidelity" should actually mean here

Fidelity isn't just frame rate and latency (though those are table
stakes — sub-50ms glass-to-glass is achievable with modern codecs and
matters enormously for anything beyond passive viewing). Fidelity is
whether the interaction model feels native to the hand holding the phone:

- **Gesture vocabulary that maps to OS semantics, not raw pointer events.**
  Two-finger scroll should scroll. Pinch should zoom *in the app*, not
  just simulate a scroll-wheel-with-ctrl. Long-press should open the
  OS-native context menu, not a client-invented overlay.
- **Precision modes.** A trackpad-relative mode for fine cursor work
  (text selection, drag-and-drop) and a direct-touch mode for
  coarse interaction (clicking a button, switching windows) — with a
  fast, discoverable way to switch between them, not a settings menu.
- **Text input that doesn't fight the two keyboards.** Typing on a phone
  while a remote desktop text field has focus is currently a mess of
  autocorrect fighting the remote app, IME state getting out of sync,
  and no good story for shortcuts (Cmd+Tab, Alt+Tab) that don't exist on
  a phone keyboard.
- **Spatial awareness for small screens.** A 27" desktop crammed onto a
  6" phone screen has a discoverability problem before you even touch
  the input question — where's the current window, what's overlapping
  what. Something like an adaptive "window is the whole screen, swipe
  between windows" mode borrowed from mobile OS conventions, layered on
  top of the actual desktop session, could close that gap.
- **OS-level hooks, not just screen scraping.** A companion agent
  running on the desktop side that exposes semantic UI info (window
  boundaries, focused element, scrollable regions) over the same channel
  as the video stream — so the mobile client can make gesture decisions
  informed by what's actually on screen, not just raw pixels.

## Rough shape of an approach

1. **Transport/codec**: build on what game streaming already solved —
   low-latency H.264/AV1 over WebRTC or a custom UDP transport, adaptive
   bitrate, frame pacing tuned for input responsiveness over raw quality.
   Not novel, just table stakes done right.
2. **Desktop-side agent**: a lightweight service (macOS/Windows/Linux)
   that does two things beyond capturing frames — exposes accessibility
   tree / window metadata for gesture-to-semantic mapping, and accepts a
   richer input protocol than "mouse move to (x,y)."
3. **Mobile client**: the actual bet. Touch-first gesture layer sitting
   between the phone's screen and the input protocol, precision-mode
   switching, a purpose-built on-screen modifier/shortcut layer, and a
   navigation model for jumping between windows/desktops that doesn't
   require zooming into a shrunk desktop to find a cursor.
4. **Validation loop**: the only way to know if a gesture vocabulary
   "feels right" is to build a thin prototype (even Mac-to-iPhone only,
   even single-app) and actually try to get real work done on it for a
   week — not benchmark latency numbers in isolation.

## Open questions worth sitting with

- Is the right wedge "general desktop control" or a narrower vertical
  (e.g., just remote-driving a code editor, or just presentation
  control) where a tighter gesture vocabulary is tractable to design
  well before generalizing?
- How much of this needs an OS-side agent with real permissions
  (accessibility APIs) vs. how much can be done from pure screen capture
  + heuristics? The former is more powerful and more friction to install;
  the latter is more portable but caps how "semantic" the gestures can
  get.
- Where does an on-device model help — e.g., inferring UI structure from
  the video frame when there's no accessibility-API access, so the
  gesture layer still gets semantic hints on a device you don't control?

## Status

Idea-stage. No code yet. Next step if this gets picked up: a throwaway
prototype scoped to one gesture (precision-mode cursor control) on one
platform pair, to see if the interaction actually feels better than a
stock RDP client before investing further.
