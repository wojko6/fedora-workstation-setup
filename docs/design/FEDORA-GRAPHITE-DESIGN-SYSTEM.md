# Fedora Graphite Design System

> **Status:** proposed living UI standard; not an installed theme or a validated workstation baseline.
>
> **Scope:** Fedora KDE Plasma / Wayland desktop experience, first-party local
> experiments and carefully integrated third-party applications.
>
> **Principle:** create the most coherent and usable Fedora desktop possible.
> Draw on successful macOS interaction patterns, but do not attempt a
> pixel-perfect macOS clone or sacrifice accessibility, stability or Linux
> conventions.

## 1. Vision and decision rules

Graphite is a *system*, not a collection of unrelated Tahoe-looking skins.
A component is successful only when it fits the whole desktop.

Design decisions are evaluated in this order:

1. **Behavioral consistency:** predictable navigation, shortcuts, commands
   and feedback across surfaces.
2. **Accessibility and clarity:** readable typography, visible focus and
   sufficient contrast beat decorative glass effects.
3. **Visual consistency:** matching semantic color, geometry, density,
   elevation and icon treatment.
4. **Native integration and maintainability:** prefer toolkit-supported,
   reversible changes to fragile global stylesheet or shell hacks.
5. **Motion and polish:** use restrained, reliable animations only after
   interaction and rendering quality are established.

Do not copy a macOS behavior solely because macOS has it. Use it when it
improves the local desktop.

## 2. Current scope and evidence boundary

| Surface | Role in Graphite | Evidence/status boundary |
| --- | --- | --- |
| KDE Plasma shell / KWin | Window management, panels, focus, compositing | Active physical KDE pilot; not a promoted reproducible restore baseline |
| Tahoe-inspired theme and icons | Visual starting point | Local customization, not proof of cross-application consistency |
| Global menu in the top panel | Shared menu placement | Locally configured; app-specific support must be checked |
| Krema Dock | Running apps, pinning, minimize interaction | Local UI integration, separate from application internals |
| AppBay | Native Plasma application-grid surface | Bounded activation and grid checks recorded in the [AppBay/Krema evidence](../kde-appbay-krema-launchpad-2026-11-11.md) |
| Flex Hub / utility widgets | Compact system controls | Local patches and behavior require independent verification |
| Finder Graphite | Reference pilot for navigation, toolbar, tab and search behavior | Separately developed local LAB application; **not** a replacement for or modification of system Dolphin |
| GTK / Electron / Flatpak / vendor apps | Cross-toolkit integration targets | No blanket claim of Graphite compliance; assess app by app |

The Fedora repository owns workstation configuration and operational evidence.
Finder Graphite keeps its own implementation/build history. This document owns
*cross-application design decisions*, not a second source of truth for
implementation-specific patches. Future local experiments must not be
described here as deployed until they are observed and validated.

The last fully accepted reproducible desktop baseline and the physically
running KDE pilot remain distinct; see [project status](../../PROJECT-STATUS.md)
and the [roadmap](../../ROADMAP.md). The design system does not promote either
status by itself.

## 3. Visual language: Graphite

### 3.1 Palette

- **Primary:** neutral charcoal / graphite. Never default to purple accents.
- **Accent:** restrained desaturated steel blue for focused or selected states.
- **Semantics:** reserved status colors for success, warning and destructive
  operations; not general decoration.
- **Depth:** separate surfaces primarily with tone, fine borders and spacing;
  avoid multiple competing gradients, heavy shadows and full-screen blur.
- **Contrast:** interface text and icons must remain readable regardless of
  wallpaper or active-window background.

The values below are **candidate design tokens, not assertions about the
currently installed theme**. Verify contrast and visual behavior in the
actual UI before adopting them as a configuration.

| Semantic token | Candidate dark value | Intended use |
| --- | --- | --- |
| background.canvas | #14171A | Main desktop application background |
| background.surface | #1D2227 | Content areas, panels, menus |
| background.raised | #272E35 | Raised controls, popovers |
| background.hover | #323B44 | Transient pointer hover |
| border.subtle | #414B55 | Separators and low-contrast outlines |
| text.primary | #E8EBEE | Primary content |
| text.secondary | #B6C0C8 | Supporting text |
| text.disabled | #87939E | Non-interactive information only |
| accent.steel | #87ACC7 | Selection, active state, focus |
| accent.steel-muted | #354B5C | Filled selected backgrounds |
| feedback.success | #83B99A | Successful result |
| feedback.warning | #E0B778 | Warnings that need attention |
| feedback.error | #E39A9A | Errors and destructive action |

Contrast is judged on the **actual foreground/background pair**, not by the
hex code alone. Aim for WCAG AA text contrast (4.5:1 normal text, 3:1 large
text) and at least 3:1 for essential UI indicators wherever applicable.
Do not use secondary or disabled colors for essential instructions unless
they remain readable. A later light-mode palette needs separate validation;
do not invert these tokens mechanically.

### 3.2 Typography

Use a single system-available sans-serif family across applications where
toolkits permit. Prefer Fedora/KDE-native font rendering and fallback
coverage, including Polish diacritics. Avoid bundling proprietary fonts or
forcing typography globally across incompatible toolkits.

**Proposed reference scale, subject to UI testing:**

| Role | Nominal size | Guidance |
| --- | --- | --- |
| Supporting metadata | 12 px | High enough contrast; never crucial information only |
| Compact control / caption | 13 px | Dense lists, secondary toolbar text |
| Standard body / control | 14 px | Default everyday reading |
| Section title | 16 px | Distinguish groups without over-emphasizing |
| Page title | 20–24 px | Use rarely, only with hierarchy |

Prefer regular and medium weights over excessive bold text. Use consistent
line height, baseline alignment, truncation, ellipsis and keyboard mnemonic
handling. Respect user font scaling and translations rather than enforcing
fixed pixel clipping.

### 3.3 Spacing, geometry and density

Proposed spacing rhythm: **4 / 8 / 12 / 16 / 24 / 32 px**.

Reference dimensions to validate on the actual display:

- compact control height: approximately **30–32 px**;
- standard button / field height: approximately **36 px**;
- prominent action height: approximately **40 px**;
- small control corner radius: **6–8 px**;
- cards, menus and dialogs: **10–12 px** radius where native styling permits;
- consistent icon alignment: match optical center, not only bitmap bounds.

These are *design candidates*, not hard-coded requirements for every toolkit.
Platform-native touch targets, accessibility scaling, text length and layout
constraints take precedence. Density should be consistent *within an
interaction class*: do not stretch every system widget to a Finder-sized
toolbar simply to force identical dimensions.

### 3.4 Icons, elevation and transparency

- Prefer one icon family and consistent optical size for system surfaces.
- Preserve recognizable application branding where replacement harms
  discoverability; do not fake upstream/vendor identities.
- Use regular, active, disabled and warning states consistently.
- Prefer subtle surface differences and a single clear separator over layers
  of borders plus shadows.
- Blur/transparency are optional and must never reduce legibility.
- Avoid white translucent panels over busy wallpapers unless text contrast
  is guaranteed and a fully opaque fallback exists.

## 4. Interaction patterns

### 4.1 Shell and application boundaries

- **Top panel:** system status, global menu where supported and compact
  system controls; avoid duplicating the same app action in several places.
- **Krema Dock:** app launching, running state, minimize/restore and pinned
  apps; no independent second favorites dock in AppBay.
- **AppBay:** launcher/search grid, not a competing dock or another full
  desktop shell.
- **Application chrome:** retain a consistent toolbar and window controls
  without hiding required functionality.

The user should understand which surface owns each action.

### 4.2 Finder Graphite as the reference pilot

Finder Graphite is the initial *design-quality reference*, not the universal
interaction layout for every application. Keep these already agreed
preferences as the reference direction:

- Default Finder layout does **not** show a permanently editable address
  field or an always-visible separate search row.
- Search is opened on demand from the upper toolbar.
- Search offers scopes equivalent to **Current folder / Everywhere**.
- Address/location entry remains accessible on demand, including keyboard
  use; do not remove functionality to simplify appearance.
- Tabs, breadcrumbs, toolbar actions and context menus must have clear
  ownership and avoid unnecessary duplicate commands.
- Multiple open tabs may legitimately display similar tab titles; do not
  treat them as duplicate UI chrome without checking tab state.
- Preserve a neutral graphite theme with modest steel-blue selection/focus
  and no unwanted purple tint.
- Finder-only stylesheet and behavioral changes must remain isolated from
  the stock Dolphin and other KDE applications.

For each Finder interaction accepted in the pilot, record *why* it works and
whether it generalizes. Do not transplant its search scope into apps where
search semantics are fundamentally different.

### 4.3 Commands, navigation, search, dialogs

- Identical actions should use comparable labels, icons and shortcuts.
- Keyboard navigation, tab order, escape/cancel and focus return must be
  predictable.
- Primary action placement should be consistent across comparable dialogs.
- Search must make its **scope** and active filters visible when relevant.
- Destructive operations require clear intent, consequences and safe
  confirmation; avoid ambiguous icon-only affordances.
- Loading, empty, error and success states need distinct, actionable feedback.
- Avoid stacked dialogs, duplicated titles, nested scrolling and unnecessary
  permanent toolbars.

### 4.4 Motion

**Proposed motion ranges for pilot testing:** approximately 120–180 ms for
small control transitions and 180–240 ms for panel/popover transitions.
Animation must be interruptible and must not delay input or create jitter.
Honor reduced-motion settings and prefer an immediate/no-animation fallback.
Do not claim an animation is smooth based solely on the monitor refresh rate.

## 5. Cross-toolkit policy

| Application family | Preferred strategy | Avoid |
| --- | --- | --- |
| Native KDE / Qt | Prefer supported style/theme APIs and native desktop integration | Unscoped changes to Qt runtime or all KDE app styles |
| GTK apps | Native GTK theming and portal-supported behavior as available | Forcing Qt assumptions into GTK widget geometry |
| Electron / Chromium apps | Supported window-decoration and theme options per application | Injecting fragile application patches or overriding vendor CSS globally |
| Flatpak | Portal/theme integration and per-app permissions/overrides | Unreviewed global sandbox permissions or rewriting application contents |
| Custom Finder Graphite | Local stylesheet and targeted behavior with rollback | Replacing the system Dolphin, its assets or MIME ownership implicitly |

Aim for **coherent appearance and behavior**, not impossible byte-for-byte
uniformity across distinct toolkit internals. Any necessary exception must
have an explicit rationale and owner.

## 6. Language, accessibility and resilience

- Use consistent Polish terminology for system and app controls; English
  documentation stays the repository standard.
- Respect [the localization style guide](../../localization/STYLE-GUIDE.md)
  and do not hard-code translated strings into layout assumptions.
- Show visible keyboard focus in steel blue on both dark and raised surfaces.
- Test keyboard-only operation, screen reader semantics where available,
  pointer use, long labels, text scaling and window resizing.
- Preserve contrast under translucency, focus/hover overlap and disabled
  states.
- Avoid icon-only commands when meaning is unclear; provide accessible
  names/tooltips and shortcuts.
- Never disable security controls, portal checks, permission prompts or
  system functionality just to mimic macOS.

## 7. Acceptance and measurement

A change is **PROPOSED**, **LOCALLY TESTED** or **ADOPTED**, never silently
promoted. A screenshot alone proves appearance, not functionality.

**Minimum review matrix per component:**

1. Compare normal, hover, focus, selected, disabled and error states.
2. Confirm pointer and keyboard interaction (including Escape and return
   focus), Polish labels and icon affordances.
3. Test windowed and maximized layouts at common scale factors
   (e.g. 100%, 125%, 150%) where supported.
4. Examine both the internal display and external monitor when applicable;
   record resolution, scale, GPU/session conditions with the test evidence.
5. Confirm menu/popover positioning, clipping, tooltips, high-DPI rendering,
   minimum widths and long text.
6. Inspect CPU/GPU cost and animation stability when changing blur, motion
   or custom rendering; do not infer frame rates without measurements.
7. Verify that stock Dolphin, desktop launchers, KDE panels, Steam and
   unrelated apps still behave normally after the change.
8. Recheck after logout/login, restart and relevant upstream updates before
   claiming persistence.

**Gate definitions:**

| Gate | Meaning |
| --- | --- |
| PROPOSED | Design principle documented; visual and runtime outcomes untested |
| LOCAL PILOT | Scope-limited change with backup and operator-visible test |
| LOCALLY TESTED | Reproducible checks with screenshots/logs and known exceptions |
| ADOPTED | Approved design decision with repeatable restore path and regression tests |
| HOLD | A blocker, regression, security issue or unresolved compatibility risk |

The workstation's overall KDE reproducible-restore acceptance is **not**
automatically achieved when an individual UI pilot reaches ADOPTED.

## 8. Implementation discipline and rollback

- Make changes narrowly scoped: user-level override or isolated LAB build
  first; system-wide style/panel changes only with explicit approval.
- Before a write, preserve original files/configuration and document a
  complete revert procedure.
- Use deterministic artifacts, hashes and short, targeted checks where
  practical. Record environment and upstream revision in *test reports*,
  not as a permanently embedded version requirement in this living spec.
- Preserve external launchers and working menu/widget mappings until the
  replacement is verified. Watch for unstable dynamic Plasma applet IDs.
- Avoid modifying stock Dolphin, vendor packages, upstream sources or Flatpak
  internals as a side effect of Finder Graphite design work.
- Restore all previous behavior on failure; no silent fallback to a
  partially styled or nonfunctional UI.
- Keep local private paths, host identifiers, raw logs and configuration
  secrets out of this public document.

## 9. Delivery sequence

1. **Inventory and screenshots:** establish a consistent baseline of
   Finder, panels, Krema, AppBay, Flex Hub and a representative Qt/GTK/
   Electron/Flatpak app set.
2. **Reference tokens:** approve a neutral palette, text hierarchy, control
   density and icon semantics after accessibility/contrast checks.
3. **Finder Graphite pilot:** refine on-demand search, tabs, navigation,
   toolbar and menu patterns in the isolated LAB.
4. **Shell convergence:** reconcile top panel, global menu, Krema, AppBay and
   utility widgets; remove duplicated affordances, not features.
5. **Cross-toolkit convergence:** use supported per-app settings to reduce
   obvious discrepancies without breaking vendor UI.
6. **Regression and restore:** repeat visual/behavior checks after upstream
   updates; promote reproducible choices only after rollback is proven.

Treat this as an ordered direction, **not authorization to change the live
workstation**. Implementation cadence remains governed by
[the Fedora roadmap](../../ROADMAP.md).

## 10. Decision-record template

For each proposed visual or interaction change, add an implementation-local
record with:

- **Surface and user problem**
- **Current observed behavior / evidence**
- **Proposed Graphite rule and any token override**
- **Reason and alternative considered**
- **Affected toolkit, applications and accessibility risks**
- **Backup, rollback and isolation boundary**
- **Validation result and unresolved exceptions**
- **Status:** PROPOSED / LOCAL PILOT / LOCALLY TESTED / ADOPTED / HOLD

**Final design test:** does the entire desktop feel like one coherent product,
rather than a collection of individually themed components? If not, favor
simplification and behavioral consistency over adding another visual effect.

## Related documentation

- [Documentation index](../README.md)
- [Krema + AppBay native integration evidence](../kde-appbay-krema-launchpad-2026-11-11.md)
- [Polish UI terminology](../../localization/STYLE-GUIDE.md)
- [Fedora project status](../../PROJECT-STATUS.md)
- [Fedora roadmap](../../ROADMAP.md)

## 11. Graphite 2.0 — direction checkpoint (2026-11-28)

**Status: PROPOSED design direction; no platform implementation or new palette adopted.**

The operator agreed to develop Graphite as a platform-neutral design standard
with Fedora KDE as the first reference platform. LiberNT is an optional
future portability target, conditional on its maturity and available native
UI APIs. Share semantic tokens and interaction requirements, not assumptions
that the same binaries, compositor or toolkit will work on both systems.
Retain existing accepted desktop behavior until separately reviewed.

Use Microsoft Fluent/Windows 10–11 and Apple HIG as complementary
inspiration, alongside native KDE conventions. Choose patterns for actual
usability, not visual imitation. Existing palette and geometry candidates
remain provisional; do not replace them with unvalidated mockup values.
Future documentation may separate Foundations, Components, Motion, Shell,
Settings, Localization, Accessibility and Platform Integration once decisions
require it. This file remains the canonical cross-application standard.

### Motion and input — candidate requirements

| ID | Proposed rule |
| --- | --- |
| GM-MENU-001 | Context menus appear at final content dimensions; no unsolicited size changes, scale/reveal-from-point, focus loss or artificial opening delay. Immediate appearance is preferred; optional opacity-only motion must not block interaction. |
| GM-SCROLL-001 | Scrolling responds immediately, supports reversal and continuous input, respects precision touchpad, keyboard and scrollbar use, and does not override reduced-motion preferences. Do not impose one wheel curve on all toolkits without evidence. |
| GM-MOTION-001 | Window and control transitions are interruptible, respect reduced motion, preserve focus and input, and never conceal layout defects. Provide an immediate fallback. |

Illustrative candidate durations (not measured or adopted): hover 80–120 ms,
press 80–100 ms, tab change 150 ms, window opening 180–220 ms, closing
150–180 ms, minimize 250 ms, restore 220 ms, desktop switch 250 ms, panel
expansion 180 ms. These refine the earlier ranges only as proposals; no
mandatory context-menu animation. Evaluate latency and frame stability in
the real session before acceptance.

The LinuxFiles pilot provides evidence for GM-MENU-001: focus loss and
post-open content changes were addressed in LF.06/LF.06B, with bounded
operator acceptance. A remaining opening-motion effect is unresolved
(LF.06C HOLD_LIMIT); private Wayland renders alone did not reproduce it.
This is not evidence that KWin is the cause, nor that the entire app
complies with Graphite. Settings scrolling remains unverified.

### Future shell and settings concepts

- Reuse [Universal Tabs for GNOME](https://github.com/wojko6/engineering-ideas/tree/main/ideas/gnome-universal-tabs)
  as prior conceptual work. Assess existing [Window Groups](https://github.com/eugene-lesnov/kwin-window-groups)
  and [HyprKwin](https://github.com/DGBooth/HyprKwin) before implementing
  Sets-style grouping. Neither is validated on this workstation; internal
  KWin API dependencies require particular compatibility review.
- Explore a Windows 10/11-inspired settings information architecture:
  searchable categories, consistent sidebar and cards, retaining native KDE
  Configuration Modules where feasible. No commitment to a new frontend,
  compositor fork or replacement configuration backend.
- Review the real user problem, available upstream solutions, maintenance cost
  and minimal acceptance test before starting a new implementation. Use
  conceptual design work to keep coding-agent tasks narrowly scoped.

All new design proposals remain separate from installation and deployment
authorization. Existing rollback and acceptance requirements remain in force.


## 12. Graphite 2.0 — approved design direction (2026-11-29)

**GDS2.01–GDS2.09: design checkpoint approved by the operator.**
Implementation, runtime acceptance and deployment remain HOLD. This section
supersedes earlier *candidate* palette and geometry values for new 2.0
prototypes; sections 1–11 are retained as historical context and general
policy. It does not modify the existing desktop or imply adoption of a live
theme. See [machine-readable reference tokens](GRAPHITE-2.0-TOKENS.json)
(GDS2.10). These are a small project-local JSON contract, not a claim of
conformance to an external design-token schema.

### Foundations — GDS2.01–04

| Decision | Selected direction |
| --- | --- |
| Palette | Graphite Charcoal, dark |
| Typography | Inter; platform sans-serif fallback with Polish glyph coverage |
| Geometry | Balanced |
| Iconography | Microsoft Fluent System Icons, regular outline for actions |

Reference colors: canvas `#1A1A1A`, surface `#242424`, raised `#303030`,
hover `#383838`, subtle border `#414141`, accent `#87ACC7`, primary text
`#E8EBEE`, secondary text `#B6C0C8`, disabled text `#87939E`, success
`#83B99A`, warning `#E0B778`, error `#E39A9A`. Use dark text on a filled
accent button. Selection, hover and focus must be distinguishable by more
than color alone when necessary. No finalized light palette.

Reference type scale: 24 / 20 / 16 / 14 / 13 / 12 logical px for page title,
section, group, body, compact and metadata; weights 400/500. Respect text
scaling and native font metrics. Balanced: 8 px controls, 12 px cards,
36 px standard controls, 32 px list rows, spacing 4/8/12/16/24/32 px.
Icons: 16/20/24/32 px according to role; keep original application branding.
Actual Fluent asset mapping, licensing/attribution and native semantic icon
fallback coverage must be verified before distribution. Do not bundle fonts
or icons without checking their applicable licenses.

### Components — GDS2.05

Reference gallery: primary, secondary and destructive buttons; text/search
fields; switches (42 x 24); checkboxes (20 x 20); tabs (36); cards (radius 12);
menus (radius 8, row 32); dialogs (radius 12); toolbar (44); sidebar rows (36);
separators (1); loading, empty, success, warning and error states.

**GDS2-SLIDER-001:** Windows 11 / Fluent-inspired slider with 4 px track,
20 px circular thumb, steel-blue active track and graphite thumb ring;
subtle hover/pressed inner-circle change. Immediate pointer and keyboard
input, visible focus, accessible value and adequate target area. The
original inactive track `#555555` needs contrast refinement; candidate
`#737373` is proposed below. Use native widget semantics, not a decorative
replacement with lost keyboard or screen-reader behavior.

### Motion — GDS2.06

Maintain GM-MENU-001, GM-SCROLL-001 and GM-MOTION-001. Reference timings:
window open 200 ms, close 160 ms, minimize 250 ms, restore 220 ms, tab/page
150 ms, hover 100 ms, switch 120 ms, context menu 0 ms (final geometry from
first visible frame). These are prototype targets, not measured runtime
results. Existing KWin window behavior and Magic Lamp remain unchanged.
Preserve interruption, reversal, immediate input, reduced motion and
native compositor ownership. Validate frame pacing on actual hardware;
do not equate a 180 Hz display with measured 180 fps rendering.

### Architecture — GDS2.07

Use a versioned central semantic token contract and small toolkit adapters
(Qt Widgets, Qt Quick/QML, Uno, GTK and web) as needed. Separate token
definitions, resource mappings, component behavior, compatibility evidence
and activation. The initial reference is Fedora KDE Wayland; LiberNT is a
conditional future target. Prefer supported toolkit hooks, no global
injection into vendor apps. Existing applications may have documented
exceptions. Check compatibility against exact application/toolkit versions
before activating adapters; reject unknown combinations, preserve the last
known-good profile and permit rollback. No terminal redesign, settings
replacement, new file-manager fork or new compositor authorized here.

### Quality — GDS2.08

Target WCAG AA contrast (normal text 4.5:1, large text and essential non-text
3:1 where applicable). Verify normal/hover/focus/pressed/selected/disabled/error,
keyboard navigation and escape/focus return, accessible labels and values,
Polish strings, long text, scaling 100/125/150/200%, resize and clipping,
motion and reduced motion, stability, resource cost and rollback. Check
unrelated application behavior. Report PASS/FAIL/NOT_TESTED separately for
each test. User design approval is not runtime acceptance.

Calculated opaque sRGB contrast for representative pairs (rounded, not
rendered UI measurements):

| Pair | Ratio | Result |
| --- | ---: | --- |
| Primary / canvas | 14.54:1 | meets target |
| Secondary / canvas | 9.42:1 | meets target |
| Accent / canvas | 7.26:1 | meets target |
| Subtle border / canvas | 1.70:1 | below target |
| Primary / hover | 9.80:1 | meets target |
| Secondary / hover | 6.34:1 | meets target |
| On accent / accent | 7.26:1 | meets target |
| Control border candidate / raised | 3.34:1 | meets target |
| Inactive track candidate / surface | 3.27:1 | meets target |
| Original inactive track / surface | 2.08:1 | below target |

Subtle borders are decorative only; propose `#808080` for essential control
boundaries and `#737373` for the inactive slider track on surface. These
additional tokens are **provisional**, not changes to the approved palette.
Other actual foreground/background pairs, focus indicators, antialiasing
and accessible widget semantics require separate review.

### Next step — GDS2.11 isolated Component Gallery

Evaluate a minimal Qt Widgets gallery first because Qt is the native KDE
reference and existing Graphite code uses Qt. Reuse an existing local
gallery or scaffold if suitable; no new product repository or daemon.
Use the token file as input, not duplicated hard-coded values. Show core
components, Fluent-style slider, menus, focus, states, Polish labels,
reduced motion and scale-friendly layout. Prototype-only; do not modify
system theme, KWin, default applications, existing production packages or
other agents' worktrees. Use an isolated build/profile, no installation,
and document actual vs missing Fluent/Inter resources. Capture reproducible
build and test results; operator visual acceptance precedes further
integration. No automatic promotion.

```text
DESIGN_DIRECTION=APPROVED
REFERENCE_TOKENS=DESIGN_CANDIDATE
RUNTIME_VALIDATION=NOT_TESTED
DEPLOYMENT_GATE=HOLD
```


## 13. Graphite 2.0 — gallery, Balanced Motion and adapter priorities (2026-11-29)

This checkpoint supersedes the unstarted-Gallery status at the end of section
12. The original section and the exact design.1 token snapshot remain
historical reference evidence. All runtime results below are reported by the
operator/Codex in the session; local source, raw logs, patches and test
artifacts have not been independently inspected from this repository.
No production installation or promotion is authorized.

### GDS2.11 — isolated reference gallery

The Qt 6 Widgets Component Gallery was built locally in
`~/Projekty/Graphite-Component-Gallery`, using the pinned design.1 input
from commit `252537e9b1031ac9aa5a97b04508ba210bbdd446`. The reported
Release build, token validation and offscreen checks at 100/125/150/200%
passed. Bundled Inter and a local Microsoft Fluent Regular subset were used;
Qt semantic icons cover missing glyphs. Asset provenance and redistribution
obligations still require review. Keyboard interaction, focus return,
slider accessibility, reduced motion and context-menu geometry at the first
Qt Show event were covered. A private Wayland session opened the gallery,
but synthetic input could not open a grabbing popup. First presented popup
frame, physical input and real KDE Wayland behavior remain unverified.

### GDS2.12A/B — reusable interaction policy

- **GM-FOCUS-001:** suppress decorative blue focus outlines following pointer
  input on non-editing controls; restore visible keyboard focus when keyboard
  navigation resumes. Preserve real focus, accessible semantics, text editing
  focus and the independent active-navigation indicator.
- **GM-REVEAL-001:** pointer-aware Fluent Reveal-inspired local illumination,
  subtle press feedback and animated tab/sidebar selection indicators.
  Preserve layout geometry, immediate input and static feedback in reduced
  motion mode.
- **GM-PERF-001:** a shared scheduler, localized/coalesced repaints, no layout
  recalculation for visual-only effects, no separate animation process and
  zero scheduler ticks when idle or stationary after transitions settle.
  Stop work for hidden or destroyed controls. Validate actual costs rather
  than promising GPU acceleration or a fixed frame rate.

Reported Release, token and four scale checks passed. The private Wayland
output was matched to KDE's 179.999 Hz refresh rate. CPU percentages below
are relative to one logical core, not total machine utilization.

| Scenario | Static hover | Dynamic motion A/B |
| --- | ---: | ---: |
| Idle | 0.004% | 0.003% |
| Sustained movement within one control | 2.7% | 14.4% |
| Rapid crossings | 14.2% | 22.1% |

Zero scheduler ticks were reported at idle, stationary hover and recovery.
Following retained warm-up allocations, the one-minute stress test showed
RSS variation of 12 KiB and PSS variation of 16 KiB. These variations are
not the absolute memory overhead of the engine and do not prove long-term
absence of leaks. Qt repaint timing is not presented FPS.

### GDS2.12D — Balanced Motion (operator visual acceptance)

The operator selected variant B and subsequently accepted its appearance in
the gallery. Reference parameters: peak Reveal opacity 18% (0.18), radius
70 logical px, fade-in 100 ms, fade-out 150 ms and immediate pointer
tracking. Keep press feedback, animated selection, keyboard focus and
reduced-motion semantics. Do not increase complexity merely to intensify
the effect. No change to Charcoal, Inter, Balanced geometry or Fluent icons.

Implementation was reported in a writable gallery copy because the original
project was mounted read-only. The patch passed an applicability check;
this does not establish that it was applied to the original. The operator
accepted the visual candidate, not a production deployment. Record the
exact candidate path/hash and retain the accepted snapshot before extraction.

The reported GDS2.12D build/regression checks passed at 100/125/150/200%.
The private Wayland runner was blocked by a D-Bus socket permission error,
so the following comparison used matched 60 Hz offscreen runs (median of
three per variant), not the earlier private-Wayland numbers:

| Metric | GDS2.12A/B | GDS2.12D |
| --- | ---: | ---: |
| Idle CPU | 0.004% | 0.004% |
| Movement within one control CPU | 6.265% | 6.257% |
| Rapid-crossing CPU | 12.599% | 11.825% |
| Final crossing stress-window CPU | 13.09% | 15.43% |
| Recovery PSS | 17,552 KiB | 17,917 KiB |
| Rapid-crossing repaint request gap p95 | 8.67 ms | 8.77 ms |

Both variants reported zero scheduler ticks and zero paints at idle and
stationary hover; all 54 measured phases reported zero layout requests.
Recovery PSS increased by 365 KiB. CPU rose in all four sustained crossing
stress windows; final window +2.34 percentage points. The measurements
support bounded idle efficiency, not a universal performance pass. Retest
physical pointer input, grabbing popups, frame presentation and sustained
load in actual KDE Wayland at 180 Hz. The original total engine-overhead
target (less than 5 MiB) is not established by comparing two dynamic
variants. Treat the target of at most one frame of input latency as
unverified.

### Central reference token revision

[GRAPHITE-2.0-TOKENS.json](GRAPHITE-2.0-TOKENS.json) is now
`2.0.0-design.2`, a documentation-level candidate carrying the accepted
Balanced Motion parameters and interaction policy. Existing palette,
typography, geometry and icon values are unchanged. The exact previous
[design.1 snapshot](https://github.com/wojko6/fedora-workstation-setup/blob/252537e9b1031ac9aa5a97b04508ba210bbdd446/docs/design/GRAPHITE-2.0-TOKENS.json)
remains available by commit. The new JSON field names and version are
proposed canonical schema mappings; the actual local GDS2.12D token file
and loader have not been inspected. JSON syntax validation is not loader
compatibility. Reconcile the schema/version and run the consumer tests
before replacing any locally pinned token file. Do not mutate the accepted
snapshot or silently make an incompatible version active.

### GDS2.13 / GDS2.14 — Graphite Qt Core

The reported read-only audit proposed and the operator approved:
`Graphite Qt Core 0.1.0`, a static Qt 6.8+ Widgets library, exported as
`Graphite::QtCore`. Qt 6.8 is the current reference minimum because the
gallery uses QChronoTimer. Keep an explicit small public API, resource
ownership and initialization/cleanup, package/version checks and native
widget accessibility. The library owns token loading/validation, palette,
typography, Fluent icon resources, shared style, motion, focus policy,
reduced motion, sliders and switches. Gallery owns its pages, labels,
actions and showcase-specific presentation.

The audit found an existing Finder Breeze-based style plugin, app-specific
QSS and SVGs, but no shared token loader or motion engine in the inspected
component. Finder's declared Qt 6.4 minimum is historical context, not a
request to raise its minimum or integrate the new library. A static library
requires consumer rebuilds for code changes; central token versioning does
not imply that arbitrary applications pick up code or resource updates
without rebuilding.

GDS2.14 extraction is approved in principle, but implementation/validation
results have not yet been supplied at this checkpoint. Preserve exact
GDS2.12D source and resources; independently build the library and a Gallery
consumer, verify exported CMake integration, loader/version compatibility,
licensing, resource lifecycle, regressions, four scale checks and matched
performance/visual parity. No global install or new remote repository.
Do not confuse extraction approval with completed extraction.

### File-manager strategy — explicit operator decision

- **Graphite Finder:** development frozen; no new visual integration or
  Qt Core adoption work. Preserve the current working default until a
  separately accepted replacement and rollback plan exist. Removal is
  conditional on successful migration to OpenXplorer, not authorized now.
- **OpenXplorer (Rust/GTK4):** selected target successor, not yet production
  accepted. Prioritize app-scoped GTK4 adapter evaluation after the relevant
  file-manager lab gates. Use shared semantic tokens and equivalent motion/
  focus rules, not the Qt binary or a blind copy of Qt geometry. Respect GTK
  native keyboard, accessibility, file operations and renderer behavior.
- **LinuxFiles (C#/Uno):** alternative/comparison only at this checkpoint;
  Uno adapter deferred while LF.09B is HOLD. Do not duplicate development
  between agents.
- Qt Core remains the reference implementation for Qt, not a prerequisite
  for running GTK4. Keep future toolkit adapters independent and versioned.
  No new standalone Graphite Files product, KDE/KWin changes or terminal
  redesign.

Before switching defaults, validate functionality, navigation, file
operations, localization, resource cost, physical input, native
integration (including portal OpenDirectory / reveal-in-folder behavior),
migration and rollback in real KDE Wayland. Verify OpenXplorer upstream
license obligations for any eventual distribution; keep original branding
and review all bundled assets. Document residual exceptions. Do not remove
Finder until the replacement has passed the agreed gate and the operator
explicitly authorizes migration/removal.

```text
GDS2.11=REPORTED_BOUNDED_TECHNICAL_PASS
GDS2.12D=OPERATOR_VISUAL_ACCEPTED
GDS2.13=REPORTED_READ_ONLY_AUDIT_COMPLETE
GDS2.14=APPROVED_IMPLEMENTATION_PENDING_REPORT
DESIGN_2_LOADER_COMPATIBILITY=NOT_VERIFIED
REAL_KDE_180HZ_PRESENTATION_AND_POPUPS=NOT_VERIFIED
FINDER_DEVELOPMENT=FROZEN
OPENXPLORER_TARGET_SUCCESSOR=YES
PRODUCTION_MIGRATION=HOLD
DEPLOYMENT_GATE=HOLD
```


## 14. Graphite Desktop 2.0 — local appearance checkpoint (2026-11-29 evening)

This section supersedes the earlier blanket prohibition on KDE appearance
changes only for the explicit, operator-approved user-local changes below.
No production file-manager migration, global Union activation, kernel,
driver, KWin behavior or terminal-specific redesign is authorized. The
canonical design.2 tokens are unchanged; the desktop mappings are bounded
implementations, not full component or motion conformance.

### GDS2.19 — window decorations

Operator moved KWin window buttons to the right: `ButtonsOnLeft=`,
`ButtonsOnRight=IAX` (minimize, maximize/restore, close), with
`BorderSize=Tiny`. A separate user-local Aurorae candidate
`~/.local/share/aurorae/themes/GraphiteCharcoal-Dark-v01` was derived from
MacGoldenGateLiquidKde-Dark (Lester Cordero Murillo, GPL-3.0). Four SVGs
(minimize, maximize, restore, close) use monochrome glyphs and eight
existing state IDs, including red close hover/press. Preserve original
16 x 16 button assets, geometry, shadow, decoration.svg and attribution.
Original theme remains the fallback. Operator visually accepted the result
and chose to keep it; maximization/restoration were demonstrated in a video.
Close hover and minimization were not independently confirmed by the video.
Do not claim 180 Hz performance from a 30 FPS capture.

### GDS2.20 — desktop palette and typography

Inter is selected in KDE: general, menus, toolbars and window titles 10 pt,
small text 9 pt, monospace Noto Sans Mono 10 pt retained. Anti-aliasing on,
slight hinting, no subpixel rendering. Font weight and exact package
inventory have not been independently verified. No terminal-specific edits.

A separate user-local `GraphiteCharcoal2.colors` was derived from
GraphiteCharcoal.colors without replacing it. The operator activated it
through the Colors KCM, using the scheme's accent. Core mappings:
view #1A1A1A, window/header #242424, button #303030, alternate/hover
#383838 where applicable, accent #87ACC7, text #E8EBEE and secondary
#B6C0C8, semantic positive #83B99A, neutral #E0B778, negative #E39A9A.
Selection uses accent fill and dark text; additional selection/link colors
are adapter-level proposals. KDE's native palette roles do not implement
every Graphite token or custom motion state. Test selected/disabled
contrast, inactive windows and varied apps before broader promotion.

### GDS2.21 — Fluent icon pilot

`~/.local/share/icons/GraphiteFluent-Dark-v01` is installed and selected.
Ten Microsoft Fluent Regular 20 SVG action mappings:
go-previous, go-next, go-up, view-refresh, edit-find, edit-cut, edit-copy,
edit-paste, edit-delete, list-add. Source retrieved from the official
Microsoft repository at a recorded commit; original SVGs, MIT license
and source hashes are retained in the local theme. KDE recoloring classes
were added. Inheritance: breeze-dark,breeze,hicolor. No wholesale file-type,
app-brand or tray icon replacement. Dolphin screenshots show readable
navigation/menu icons and steel-blue folders; folder icons are inherited
and not newly authored. Full ten-icon runtime coverage and contrast on
selected/disabled/light backgrounds are not verified.

Operator readback confirmed:
```text
ColorScheme=GraphiteCharcoal2
Theme=GraphiteFluent-Dark-v01
widgetStyle=Breeze
```

### GDS2.22 — Union geometry pilot, not system deployment

Installed environment: Qt 6.11.2-3.fc45, plasma-union 6.8.3-1.fc45.
UnionWidgetsStyle.so is owned by plasma-union; Breeze and Kvantum plugins
remain available. Union's bundled Breeze CSS style is BSD-2-Clause,
authors Arjen Hiemstra and Akseli Lahtinen, input version 1. Metadata labels
Union in development and its system style entry Hidden=true. It is a
candidate native KDE styling adapter, not yet a stable replacement for
Breeze. Preserve original packages and license notices.

Reference files under /usr/share/union/styles/breeze/contents/css:
variables.css defines geometry and kcolorscheme role mappings; button.css,
bars.css, check.css, text.css, tabs.css, popup.css, delegate.css and other
files style separate control families. Local styles inherit a copied
reference implementation, not an automatically updated upstream overlay.

Local LAB root: ~/Projekty/Graphite-Union-LAB. Installed user styles:
- graphite-balanced-v01: corner radius 5 -> 8 px.
- graphite-balanced-v02: button default size 32 -> 36 px; font KCM opened
  successfully. Actual control dimensions and Qt Quick coverage unmeasured.
- graphite-balanced-v03: imported graphite-slider.css with 4 px orientation
  dimension overrides and a target 20 px circular handle, accent center
  and static hover/press colors. KDialog appeared to show a second track.
- graphite-balanced-v04: removed the forced orientation dimensions,
  preserved native track geometry and Fluent-like handle styling. The
  dense KDialog marks still resemble a second track.

Comparison of native Breeze, original Breeze Union and v02 showed the
extra band in unmodified Union as well. A separately compiled minimal
Qt Widgets QSlider probe, launched with
`QT_STYLE_OVERRIDE=Union UNION_STYLE_NAME=graphite-balanced-v04`, printed
`STYLE: "union"`. Both NoTicks and TicksAbove with interval 10 appeared
correct in the wider test window. This supports the dense-tick rendering
hypothesis, rather than proving a duplicate groove or a Graphite-only bug.
Exact KDialog interval and dense-tick behavior at matched widths remain
unverified. Do not remove meaningful tick marks globally.

Next GDS2.22I: one bounded native control gallery, comparing Breeze and
v04 for horizontal/vertical sliders, dense and sparse ticks, focus,
disabled/hover/pressed states, buttons, text fields, tabs, combo boxes,
checks/switches and popup behavior. Test narrow widths and scaling,
keyboard/mouse/physical Wayland interaction and Qt Quick separately.
No additional variants or global activation until the pilot is assessed.
Balanced Motion, pointer-aware Reveal and real frame/performance parity
are not implemented or verified in Union. Qt Core extraction remains
pending evidence; GTK adapter remains the independent OpenXplorer priority.

Use isolated process launch with QT_STYLE_OVERRIDE=Union and
UNION_STYLE_NAME=graphite-balanced-v04; no environment export in the
desktop session. Return to ordinary launches with Breeze. Existing
appearance fallbacks: previous GraphiteCharcoal color scheme, breeze-dark
icons, MacGoldenGateLiquidKde-Dark decoration, previous font choices.
Verify exact configuration backups before any restoration. No restore
baseline promotion. A 92% inotify instance warning was observed;
max_user_instances=128, max_user_watches=118831. Diagnose owners before
changing limits; no sysctl changes were made.

Graphite Sets is deferred: possible compositor-level window grouping
rather than embedding arbitrary foreign application windows into GTK4.
No HyprKwin/KWin behavior changes or Sets implementation at this checkpoint.

```text
DESKTOP_APPEARANCE=OPERATOR_APPROVED_LOCAL_PILOT
UNION_V04=LAB_VISUAL_SLIDER_PASS_BOUNDED
DENSE_TICKS=OPEN
UNION_GLOBAL_STYLE=NO
SYSTEM_WIDGET_STYLE=BREEZE
GDS2.22I=NEXT
GRAPHITE_MOTION_UNION=NOT_VERIFIED
FINDER_DEVELOPMENT=FROZEN
PRODUCTION_MIGRATION=HOLD
DEPLOYMENT_GATE=HOLD
```
