# Windows Accessibility Coverage — What's Actually Known

*How much of the Windows app ecosystem exposes a usable UIA tree, and how
we know.*

*Last updated: 2026-08-15 · Status: researched; partially answers Step 0*

---

## The short answer

**There is no published quantitative survey of Windows desktop
accessibility.** No WebAIM Million equivalent. The web gets an annual
census of the top million homepages; the desktop gets nothing comparable.

**But a de facto survey exists, and it's better than a paper would be:
NVDA's source code.**

---

## NVDA's `appModules` — the real survey

NVDA is the most mature consumer of Windows accessibility trees in
existence: free, open source, decades old, used daily by people whose
computing depends on it, with no commercial incentive to cut corners.

It ships **~78 hand-written per-application modules**
(`source/appModules/`). Each one exists because a specific application
needed specific workarounds to be usable. That directory *is* the survey —
a list, maintained by people with the strongest possible motivation to
keep it accurate, of which Windows applications don't just work.

Relevant entries, grouped for our purposes:

| Category | Modules present | What it tells us |
|---|---|---|
| **Terminals (3rd party)** | `mintty` (Git Bash/Cygwin), `putty`, `securecrt`, `ttermpro` (Tera Term) | Third-party terminal emulators **all** needed custom handling |
| **Monitoring / system** | `taskmgr`, `mmc` (Services, Event Viewer), `systemsettings`, `explorer` | These needed work — **but the work was done and is readable** |
| **Dev tools** | `code` (VS Code), `devenv` (Visual Studio), `eclipse`, `javaw` | Electron and Java both need shims |
| **Office / productivity** | `excel`, `winword`, `powerpnt`, `outlook`, `soffice` | Even Microsoft's own apps need modules |
| **Chat / comms** | `teams`, `zoom`, `skype`, `whatsapp_root`, `mirc` | Modern Electron-based comms apps all need handling |

Note what's *absent*: `cmd`, `powershell` and `windowsterminal` have no
dedicated modules — NVDA handles built-in consoles through a shared
`winConsoleUIA` path instead.

> **This is a third independent convergence on "per-app work is required."**
> Citrix ended up needing an ISV SDK. hopTo ended up shipping app-specific
> builds (MAX-IE). NVDA — mature, free, and with every reason to prefer a
> general solution — ships ~78 per-app modules. Three parties, three
> decades, same conclusion. Conclusion 9 in [`NOTES.md`](../NOTES.md)
> should be treated as near-settled rather than a working assumption.

**And it's borrowable.** For any application we target, an existing NVDA
appModule is a free, working, open-source head start on our manifest —
somebody has already worked out what that app's tree gets wrong.

---

## Terminals — better than feared

This was flagged as the most likely killer in
[`spec-v1.md` §9](spec-v1.md#9-the-biggest-risk-named-plainly), on the
theory that terminals render text into a grid and expose nothing. Partly
wrong, and the correction is favourable:

**Built-in consoles work.** NVDA reads CMD, PowerShell and Windows
Terminal correctly; they expose content through UIA, and NVDA has a
dedicated `winConsoleUIA` implementation for them.

**Better: Windows Terminal emits UIA notifications containing new text as
it is written.** That is a **push event stream of terminal output** —
exactly what a live monitoring projection wants, and it removes the need
to poll. This is a materially better foundation than the spec assumed.

**Known rough edges**, from NVDA and Terminal issue trackers:
- Access after scrolling long output has been buggy
  (`nvda#11740`)
- Movement by page is an open request (`microsoft/terminal#13756`)
- Whitespace handling and visible-vs-scrollback bounds have needed fixes
- Third-party terminals (PuTTY, mintty, SecureCRT, Tera Term) all need
  per-app handling — the built-ins are the good case, not the norm

**Reference implementations to read before writing any code:**
- `nvda/source/NVDAObjects/UIA/winConsoleUIA.py` — NVDA's console handling
- `mltony/nvda-console-toolkit` — a community add-on dedicated to console
  accessibility edge cases

---

## The known-bad category

Consistent across sources: applications that draw their own pixels and
skip the UIA provider interface appear in the tree as **a single opaque
element with no children.** Named examples:

- Games
- Some terminal emulators (third-party)
- 3D modellers
- Legacy ActiveX controls
- Custom-drawn enterprise controls generally

One characterisation worth keeping: applications fall on a spectrum from
"totally inaccessible" — where the window object is the only exposed
control — to "nearly accessible," and a meaningful number sit at the
totally-inaccessible end. Accessibility frameworks are, in the words of
one source, "frequently ignored."

The pattern to internalise: **standard controls are fine, custom-drawn
controls are invisible, and the apps most worth automating are
disproportionately custom-drawn.** That's the fundamental tension.

---

## Corroboration from the AI agent world

The computer-use agent field has been running into this same wall and
publishing about it, which is a useful independent check:

- **OSWorld** and **WindowsAgentArena** both supply a11y trees to agents
  alongside screenshots, treating the tree as a first-class input.
- WindowsAgentArena combines the system accessibility tree with
  Set-of-Marks prompting **and pixel-based element detectors** — i.e. it
  does not trust the tree alone.
- Later work (WindowsWorld, UI-CUBE) notes that structural a11y metadata
  is "often incomplete or insufficient for visually dense professional
  interfaces."
- One framing seen in the tooling space: accessibility tree vs. screenshot
  is **"a router, not a binary choice"** — pick per surface.

This directly supports the spec's **pixel escape hatch** decision. The
agent world independently concluded that tree-only is not viable and that
a vision fallback is mandatory. We should treat the hybrid as the design,
not as a concession.

---

## What this changes for Step 0

Step 0 (inspect the real target apps with Accessibility Insights) is
**still worth doing** — nothing here tells us about *your* specific
monitoring surfaces, and that's the actual question.

But it's now a narrower, better-informed exercise:

1. **Expect built-in consoles to pass.** Check them, but don't be
   surprised when they work. Test scrollback and long output specifically,
   since that's where the known bugs live.
2. **Check NVDA's `appModules` first** for each app you care about. If a
   module exists, read it — it tells you what's broken and how someone
   already worked around it. If none exists, that's mildly good news
   (nothing needed fixing) or bad news (nobody ever tried); the inspector
   settles which.
3. **Assume third-party terminals need work.** All four in NVDA's list do.
4. **Sort your targets into standard-controls vs. custom-drawn** early.
   That single split predicts most of the outcome.

---

## Sources

- [NVDA `source/appModules`](https://github.com/nvaccess/nvda/tree/master/source/appModules) · [`winConsoleUIA.py`](https://github.com/nvaccess/nvda/blob/master/source/NVDAObjects/UIA/winConsoleUIA.py) · [`appModuleHandler.py`](https://github.com/nvaccess/nvda/blob/master/source/appModuleHandler.py) · [NVDA Developer Guide](https://download.nvaccess.org/documentation/developerGuide.html)
- Console accessibility: [nvda#13781 (Terminal UIA notifications)](https://github.com/nvaccess/nvda/issues/13781) · [nvda#11740 (console scrolling)](https://github.com/nvaccess/nvda/issues/11740) · [microsoft/terminal#13756 (movement by page)](https://github.com/microsoft/terminal/issues/13756) · [nvda-console-toolkit](https://github.com/mltony/nvda-console-toolkit/blob/main/README.md)
- Tooling: [Accessibility Insights](https://accessibilityinsights.io/) · [Inspect (Win32)](https://learn.microsoft.com/en-us/windows/win32/winauto/inspect-objects) · [Windows accessibility testing tools](https://learn.microsoft.com/en-us/windows/win32/winauto/accessibility-testingtools) · [Desktop accessibility inspectors (Quorum)](https://quorumlanguage.com/tutorials/accessibility/desktopaccessibilityinspectors.html)
- Agent benchmarks: [WindowsAgentArena](https://arxiv.org/html/2409.08264) · [OSWorld](https://proceedings.neurips.cc/paper_files/paper/2024/file/5d413e48f84dc61244b6be550f1cd8f5-Paper-Datasets_and_Benchmarks_Track.pdf) · [WindowsWorld](https://arxiv.org/html/2604.27776v1) · [UI-CUBE](https://arxiv.org/pdf/2511.17131) · [LUMOS](https://arxiv.org/pdf/2606.30697)
- [Accessibility tree vs screenshot: a router, not a binary choice](https://t8r.tech/alternative/compare/accessibility-tree-vs-screenshot-automation)
- [Making custom controls accessible](https://www.codemag.com/Article/0810072/Making-Custom-Controls-Accessible) · [DevExpress WinForms accessibility](https://docs.devexpress.com/WindowsForms/404293/build-an-application/accessibility)

### Confidence notes

- **High:** that no published quantitative survey exists; that NVDA ships
  ~78 appModules; that built-in Windows consoles expose text via UIA and
  Windows Terminal emits UIA notifications for new output; that
  custom-drawn controls appear as opaque single nodes.
- **Medium:** the exact appModule count — the directory listing may have
  been truncated, and modules are added and removed over releases. Treat
  ~78 as an order-of-magnitude fact, not a precise one. Worth recounting
  from a clone before quoting it anywhere public.
- **Unknown, and the actual question:** whether *your* specific monitoring
  targets expose anything useful. Step 0 still stands.
