# Fedora Workstation Engineering Roadmap

**Status:** active roadmap  
**Historical physical host snapshot (2026-11-10):** Fedora 45 / KDE Plasma 6.8.2 / NVIDIA 620.70.06  
**Last accepted reproducible baseline:** Fedora 44 / GNOME Shell 50.5 / Wayland (historical; Fedora 45 promotion pending)  
**Umbrella tracker:** [Issue #17](https://github.com/wojko6/fedora-workstation-setup/issues/17)

This document is the canonical technical roadmap for the Fedora workstation
project.

The GitHub Project tracks execution state. Individual GitHub issues contain
detailed acceptance criteria. PROJECT-STATUS.md remains the source of truth for
what is already physically accepted.

The roadmap must never blur planned work into the accepted desired state.

## 2026-12-13 — OpenXplorer R4.2 maintenance checkpoint

- Local R4.2 RPM installation confirmed; bounded context-menu acceptance PASS. Development closed, MAINTENANCE. No new implementation task is opened by this documentation update.
- R4.2 rollback, Meta+E and pinned icon are not separately confirmed. Historical R3 results and R3-to-R2 procedures retain their original scope.
- Fedora 45/KDE clean-room restore and general DEPLOYMENT_GATE remain HOLD; the accepted Fedora 44/GNOME reproducible baseline does not change. Graphite Desktop remains deferred, Finder discontinued. Installer PR #70 remains an unmerged draft.

## 2026-12-07 — Historical bounded file-manager migration and maintenance

- OpenXplorer 2.0.29 Fedora r3 locally accepted; migration CLOSED, local deployment PASS, MAINTENANCE. The operator reported 5/5 later directory-handler and Meta+E checks passing. Graphite Finder discontinued after separately approved cleanup and passing postcheck; older Finder-default plans and checkpoints are historical.
- Preserve the r2 rollback point. Shared KDE bus, full R3.06, remaining device/theme checks and actual r2 rollback launch remain NOT_TESTED. The historical 160/160 laboratory cases were not rerun at deployment.
- General DEPLOYMENT_GATE=HOLD. Fedora 44/GNOME remains the last accepted reproducible restore baseline; Fedora 45/KDE clean-room restore HOLD. Installer #70 remains draft and not mergeable; no installer promotion. [Dated checkpoint](docs/WORKLOG-2026-12-07.md).

## 2026-11-28 — Browser efficiency checkpoint

- Within-Brave optimization complete for bounded operator-reported tests: memory discard, H.264/HEVC/VP9 VA-API and interactive stability; retain local configuration. [Evidence and rollback](docs/labs/browsers/results/2026-11-28-brave-origin-efficiency.md).
- Follow-up: GPU sandbox and Yama policy review, ANGLE diagnostics, Mesa/Freeworld compatibility and codec regression checks after updates. No security-policy change approved; actual rollback not exercised.
- Matched cross-browser comparisons and migration gates remain pending; no installer or restore baseline promotion.

## Last fully validated reproducible baseline (historical)

~~~text
Fedora 44
GNOME Shell 50.5
Wayland

PASS=277
WARN=0
FAIL=0
SKIP=0
VERIFY_RC=0
~~~

Future work must preserve this baseline unless a new one is deliberately
promoted through the documented validation process.

## 2026-11-21 — issue backlog reconciliation (GitHub-only)

- [#15](https://github.com/wojko6/fedora-workstation-setup/issues/15) closed as **not planned**: do not modify VSCodium translations locally. This is a scope decision, not completed localization testing.
- [#27](https://github.com/wojko6/fedora-workstation-setup/issues/27) and [#28](https://github.com/wojko6/fedora-workstation-setup/issues/28) were already closed **completed**; umbrella [#17](https://github.com/wojko6/fedora-workstation-setup/issues/17) is checked accordingly. Recurring [#14](https://github.com/wojko6/fedora-workstation-setup/issues/14) stays open.
- [#12](https://github.com/wojko6/fedora-workstation-setup/issues/12), [#13](https://github.com/wojko6/fedora-workstation-setup/issues/13), [#32](https://github.com/wojko6/fedora-workstation-setup/issues/32) and [#51](https://github.com/wojko6/fedora-workstation-setup/issues/51) now distinguish dated Fedora 44/NVIDIA 615 investigations from the Fedora 45/NVIDIA 620 post-upgrade checkpoint. **Clean-room recovery, extended suspend testing and desired-state promotion remain HOLD.**
- [#50](https://github.com/wojko6/fedora-workstation-setup/issues/50) remains a long-term architecture idea linked to existing restoration/migration issues; no duplicate implementation issue is needed.
- [PR #57](https://github.com/wojko6/fedora-workstation-setup/pull/57) merged into `main`; superseded PRs #9 and #67 closed unmerged. No host-side or runtime change followed from this cleanup.

## 2026-11-21 — Krema Graphite Fan Stack integration gates (lab only)

- **Operator evidence:** v0.5 showed the native Downloads fan with clipping/offset; v0.6 compiled but failed to open; v0.7 logged launcher click, match and `POPUP_VISIBLE=true` with a misaligned popup; v0.8 showed improved visual anchor placement but **the test harness crashed in its cleanup diagnostics** (`pilot: unbound variable`). The operator **manually restored** production Graphite Animation v0.1 and verified one live Krema process. `FAN_STACK_V08=LAB_ONLY`, **not accepted production behavior**.
- **Gate 1 — mandatory test harness repair:** use a restoration path that cannot be stopped by logging/diagnostic failures; explicitly handle failed starts, signals, interrupted tests and single-instance checks. Demonstrate automatic restore of the original user service and unchanged configuration, including an induced diagnostic failure. Until passed: `AUTO_RESTORE_FIX=REQUIRED` and no new live pilot.
- **Gate 2 — geometry:** replace the trial fixed `-280` shift with the actual dock icon position; move both the popup visualization and its Wayland input surface, and verify changing dock item counts, hover magnification and the external display's available area.
- **Gate 3 — runtime acceptance:** bounded repeated open/close, file actions, Escape/outside-click, window previews, clean single-instance shutdown/restart and logs/screenshots. No assumption that v0.8 passed clickability merely because a screenshot looked correct.
- **Production boundary:** keep Graphite v0.1 active; do not overwrite the Krema RPM, the autostart drop-in or `kremarc` for this experiment. Fedora 45/KDE clean-room restore and desired-state promotion remain **HOLD**.

## 2026-11-21 — Krema Graphite dock inspiration from Cutefish and LordOS (research only)

**Scope:** design inspiration for the existing Krema Graphite / Fedora 45 KDE Wayland lab, **not** a code import, runtime change, production acceptance or Fedora 45 restore-baseline promotion. Keep Graphite Animation v0.1 as the active production dock. No new issue, file or installation is required merely to record this proposal.

### Evidence and reusable ideas

- **Cutefish dock:** [`dock_magnification.cpp`](https://github.com/cutefishos/cutefish-compositor/blob/main/src/shell/dock/dock_magnification.cpp) and [`dock_magnification.h`](https://github.com/cutefishos/cutefish-compositor/blob/main/src/shell/dock/dock_magnification.h) implement a time-step-aware, critically damped focus spring (`kFocusSettleMs = 120`), a 140 ms magnification ramp and a mapping with roughly 3.5 icon slots of influence. The dock is part of Cutefish's own compositor; only the **algorithmic idea** is a suitable Krema/QML experiment, not its compositor-specific integration.
- **LordOS dock:** [`Dock.jsx`](https://github.com/lordbasex/LordOS/blob/main/themes/default/components/Dock.jsx) and [`docs/DOCK.md`](https://github.com/lordbasex/LordOS/blob/main/docs/DOCK.md) use a cosine-based hover scale and a separate drag/reorder model: 6 px drag threshold, 150 ms neighbour glide, ~60 px drag-out cue after 350 ms, and a 320 ms optional removal animation. Its edge-aware popup placement, stable drop-slot geometry and pause of magnification during dragging are useful interaction references. LordOS uses its own shell/runtime and cannot be integrated wholesale into Plasma/KWin.
- **Krema baseline:** upstream [`isac322/krema`](https://github.com/isac322/krema) already provides parabolic/in-place hover zoom, Qt Quick/QML animations, Wayland Layer Shell integration, KDE task models, PipeWire window previews, keyboard access and configurable visibility. Preserve the existing Graphite theme and functionality rather than replacing the dock or adopting another compositor.

### Ordered experiment backlog (no implementation approved)

1. **Keep the safety gate first.** Repair and verify the automatic pilot rollback/test harness from the Fan Stack section above, including injected diagnostic failures, signals and a single production instance. `AUTO_RESTORE_FIX=REQUIRED` blocks any new live pilot.
2. **Finish Fan Stack geometry before visual polish.** Anchor the Downloads fan to the actual **magnified/visual** dock icon and constrain the popup **and its Wayland input surface** to the external monitor's available geometry; test shifting icon counts, hover zoom and hit targets. Do not assume the v0.8 screenshot establishes clickability. Repeat open/close, Escape/outside-click, file actions and cleanup checks.
3. **Isolated hover-spring A/B pilot.** Compare the current responsive Krema zoom against a time-step-independent, critically damped focus spring inspired by Cutefish. Make it opt-in and easy to revert; include safeguards for fast cursor movements, mouse leave/re-entry, open menus, previews and rearranging icons. Measure frame-time distribution, input response and visual stability on the external 2560x1440 @ 180 Hz monitor; do not claim a 180 fps pass without measurements.
4. **Optional drag-and-drop usability pilot.** Evaluate LordOS-style stable drop gaps, smooth neighbour moves, clear drag-out/remove cues and drag cancellation; avoid accidental unpinning, preserve KDE task/launcher identity, and keep zoom/drag hit-testing predictable.
5. **Graphite visual coherence only after functional tests.** Compare tooltip/menu/fan anchoring and subtle translucency; retain neutral graphite with restrained steel-blue accents and **no purple**. Do not replace the existing KWin/Plasma stack or impose heavyweight blur.

**Promotion/rollback:** source review and licensing check precede any code reuse; run experiments in a separate build/profile with unchanged system RPM, user service/autostart and `kremarc`. Record A/B logs, screenshots, reproducible tests and automatic restoration results. Production rollout and Fedora 45/KDE desired-state promotion remain **HOLD** until the existing gates pass.

## 2026-11-20 — documentation reconciliation of PR #58 and Finder v1.9

- [PR #58](https://github.com/wojko6/fedora-workstation-setup/pull/58) was **merged on 2026-11-16 to `feature/fedora45-kde-graphite-restore` only**, **not to `main`**. Its merge records source history for the feature branch; it does not promote the Graphite restore design to the accepted production baseline. [Draft PR #57](https://github.com/wojko6/fedora-workstation-setup/pull/57) remains **open/unmerged**.
- On **2026-11-16**, the operator confirmed [Finder KDE LAB v1.9](docs/finder-kde-lab-deployment-2026-11-16.md) as the local GIO default for user directories, working `gio open`, `xdg-open` and `Meta+E`, and bounded portal app-ID registration. These measured application-default and launch checks supersede the **Nov 15 Finder-default HOLD** only in that tested scope. Dolphin's system RPM remained intact.
- **Still HOLD:** persistence after relogin, additional portal behavior, extended Finder stability, A6588.1 dialog/process ownership, complete Fedora 45/KDE desired-state verification, independent recovery and clean-room restoration. The last accepted reproducible baseline remains **Fedora 44/GNOME**. No new host measurement or system change was performed for this documentation correction.

The 2026-11-15 section below is intentionally preserved as a **dated historical checkpoint**: its then-pending PR #58 and Finder-default statements are not current.

## 2026-11-15 — publication reconciliation and remaining desktop gates

- **Published source evidence:** [Nov 13/14 Finder Graphite worklogs](docs/WORKLOG-2026-11-14.md)
  are on `main` through [PR #59](https://github.com/wojko6/fedora-workstation-setup/pull/59).
  These record bounded GUI work, an earlier actual crash and partial repairs,
  with the A6588.1 runtime dialog-origin audit still pending.
- **Separately pending:** [Draft PR #57](https://github.com/wojko6/fedora-workstation-setup/pull/57)
  retains the SDDM/Finder source checkpoint; [Draft PR #58](https://github.com/wojko6/fedora-workstation-setup/pull/58)
  targets the Fedora 45 Graphite restore-design feature branch, not `main`.
  Do not infer those unpublished documents are accepted current-state evidence.
- **Gate unchanged:** Fedora 45/KDE physical operations were last boundedly
  documented on November 10. A repeated clean-room restore, complete desired-state
  verifier, Finder default-launcher acceptance, and independent recovery proof
  remain **HOLD**. No desktop install, source promotion or other runtime action
  follows from this documentation reconciliation.
- [Bounded cross-document review](docs/audits/2026-11-15-documentation-consistency.md).

## 2026-11-10 — operating system upgrade complete; desired-state migration remains open

The physical workstation now boots **Fedora 45**, kernel **7.3.3-300.fc45.x86_64**, with KDE Plasma 6.8.2/Wayland and NVIDIA **620.70.06 Open**. Verified bounded postflight includes a functional external monitor, S3 suspend/resume with one NVIDIA `NV_ERR_NO_MEMORY` warning, a running local ASUS/Pi-hole Alloy → Loki → Grafana pipeline, VirtualBox kernel modules and UEFI VM start, and zero failed user units after the IMSettings XDG override. [Worklog](docs/WORKLOG-2026-11-10.md).

**Do not equate successful physical upgrade with reproducible baseline promotion.** Issue #13's operating-system-transition gate has advanced, but the Fedora 45 clean-room rebuild, revised manifests/verifier, full security/desktop acceptance and proven independent restore **remain open**. GNOME 50.5 clean-room and `PASS=277` evidence below is historical. No new issue is created for this documentation-only reconciliation.

## Operating pilot update — 2026-11-04 (non-promoted)

The operator's physical workstation is reported on Fedora 44 / **KDE Plasma 6.8.2** / NVIDIA **610.57.04**, while this repository's *accepted reproducible* restore baseline remains Fedora 44 / GNOME 50.5. A separate [Fedora 45/NVIDIA 620 B1–B8 preflight](docs/upgrade-preflights/2026-11-04-fedora45-nvidia620.md) is source/package evidence only; **B9 not executed**, major upgrade **HOLD**, KDE desired-state promotion pending. Record future acceptance and rollback evidence before updating baseline pins.

## 2026-11-07 KDE localization and update gate — documentation-only checkpoint

The physical Fedora 44 / Plasma 6.8.2 operating pilot gained two visually accepted Polish user-level gettext catalogs for Mac Tahoe Liquid KDE (B291/B292, 54 + 45 strings). Their `.po`/`.mo` archives and an opt-in restore helper are preserved under [`localization/kde-tahoe/`](localization/kde-tahoe/README.md), independently from the accepted GNOME installer and verifier. On the same date, a read-only DNF5 audit reported ten NVIDIA 610.57.04 versionlocks, nine bounded utility upgrades + one dependency in an `--assumeno` trial, and four pending Flatpak updates; **nothing was installed**. The [2026-11-07 worklog](docs/WORKLOG-2026-11-07.md) holds exact evidence and the deferred next-session review.

**Roadmap gate unchanged:** continue selective updates only after dry-run review. KWin/Mesa/NVIDIA/kernel, Fedora 45 and the upstream Tahoe theme are **HOLD** on the production KDE desktop; issue #12 KDE coexistence, issue #14 lifecycle and issue #51 suspend/resume remain the existing tracking channels. Do not promote KDE or change accepted GNOME pins based solely on this operator-confirmed visual/metadata checkpoint.

## Cross-project test candidates (non-operational)

The single [`docs/TEST-WATCHLIST.md`](docs/TEST-WATCHLIST.md) catalogs optional
external applications and experiment candidates for the Fedora desktop,
local AI assistant and ASUS homelab. It uses four explicit evaluation statuses,
P1–P3 priorities, existing issue links and narrow first-test/rollback gates.
Items such as NectarLink and the read-only MCP proposal **are not accepted
installations** and do not override the accepted GNOME baseline, the KDE
operational HOLD decisions or the production ASUS roadmap. No new issue is
required merely to record a candidate.

## Roadmap principles

1. Preserve the accepted GNOME workstation before adding new features.
2. Prefer non-mutating preflight and clean-room validation before physical
   changes.
3. Keep desired-state changes fail-closed where practical.
4. Separate recurring lifecycle maintenance from one-time feature work.
5. Require rollback or a disposable test environment for risky changes.
6. Re-run dedicated checks plus the full verifier after material desired-state
   changes.
7. Do not promote a Fedora/GNOME baseline based only on a successful update,
   boot or package transaction.
8. Keep machine-specific data, credentials and private recovery material outside
   public Git.

## NOW — hardening and engineering maturity

These items strengthen the existing accepted baseline without deliberately
changing the desktop environment.

### #27 — GNOME extension archive provenance

[Harden GitHub-sourced GNOME extensions with archive SHA-256 verification](https://github.com/wojko6/fedora-workstation-setup/issues/27)

- add audited SHA-256 verification for GitHub-sourced extension archives;
- fail closed on missing or incorrect archive digests;
- preserve exact commit, UUID, runtime-version and final-tree integrity checks.

### #28 — authoritative SELinux AVC verification

[Improve SELinux AVC verification using the audit subsystem](https://github.com/wojko6/fedora-workstation-setup/issues/28)

- prefer ausearch / the audit subsystem for current-boot AVC and USER_AVC evidence;
- distinguish unavailable evidence from a verified zero-denial result;
- keep SELinux policy itself unchanged.

### #29 — reproducible Flatpak locking

[Add reproducible Flatpak locking and controlled version promotion](https://github.com/wojko6/fedora-workstation-setup/issues/29)

- lock repository-managed Flatpaks by origin, branch and accepted OSTree commit;
- detect Flatpak drift;
- make upgrades deliberate promotion events rather than implicit restore-time
  changes.

### #30 — independent history-aware secret scanning

[Strengthen secret scanning with an independent history-aware scanner](https://github.com/wojko6/fedora-workstation-setup/issues/30)

- retain the project-owned scanner;
- add a second pinned independent scanner;
- scan complete reachable Git history;
- fail closed without printing secret values into CI logs.

### #31 — installer preflight / check mode

**2026-11-26 source-state reconciliation (not a runtime test):** installer preflight/check-mode [issue #31](https://github.com/wojko6/fedora-workstation-setup/issues/31) remains open. [PR #70](https://github.com/wojko6/fedora-workstation-setup/pull/70) is OPEN/DRAFT, HEAD `3340d9fd664bc747463ffbc3cfa7cd85fbf3d9a1`; [Static checks run 45628171780](https://github.com/wojko6/fedora-workstation-setup/actions/runs/45628171780) completed successfully on that exact HEAD. The candidate is not on `main`; review, Fedora 44/GNOME clean-room replay and physical acceptance remain pending. Do not use the candidate's `--check` instructions as an installed `main` capability. Historical Fedora 44/GNOME 50.5 restore evidence is unchanged; Fedora 45/KDE restore and deployment remain HOLD.

[Add installer preflight/check mode before applying workstation mutations](https://github.com/wojko6/fedora-workstation-setup/issues/31)

Target flow:

~~~text
check
  ↓
operator-readable plan
  ↓
apply
  ↓
session restart / reboot where required
  ↓
verify
~~~

The first objective is to detect common late-stage failures before the first
mutation and reduce partial convergence, not to invent a universal transaction
engine.

### #33 — stricter CI and static-analysis gates

[Harden CI and static-analysis gates](https://github.com/wojko6/fedora-workstation-setup/issues/33)

- raise ShellCheck from error-only to at least warning-level enforcement after
  reviewing current findings;
- make the Fedora CI environment more reproducible;
- keep workflow dependencies deliberately pinned and maintainable.

## CONTINUOUS — lifecycle maintenance

### #14 — package, extension and localization pins

[Maintain package, GNOME extension and localization pins](https://github.com/wojko6/fedora-workstation-setup/issues/14)

This issue is intentionally recurring rather than a one-time project.

~~~text
upstream change detected
        ↓
compatibility / source review
        ↓
update candidate pins
        ↓
dedicated localization / integrity checks
        ↓
physical validation
        ↓
promote accepted desired state
~~~

Do not change versions or hashes merely to silence drift detection.

## NEXT — major validation milestones

These items have higher operational impact and should follow the near-term
hardening work or begin only when their prerequisites are available.

### #32 — refresh disaster recovery and exercise bare-metal restore

[Refresh disaster-recovery generation and exercise a controlled bare-metal restore](https://github.com/wojko6/fedora-workstation-setup/issues/32)

- create a fresh private DR generation from the current accepted baseline;
- verify archive and stream integrity;
- rehearse a restore onto a spare or secondary disk;
- validate EFI/boot, Btrfs, repository reconciliation, Secure Boot/NVIDIA,
  networking and the full verifier on the restored host.

A destructive restore must never target the only known-good system disk.

### #13 — Fedora major-upgrade readiness

[Maintain Fedora major-upgrade readiness and validation workflow](https://github.com/wojko6/fedora-workstation-setup/issues/13)

~~~text
target-release repository review
        ↓
GNOME extension / localization compatibility review
        ↓
clean-room upgrade / rebuild
        ↓
remediation
        ↓
physical upgrade
        ↓
full verifier
        ↓
new baseline promotion
        ↓
DR refresh
~~~

The detailed operational procedure remains in docs/UPGRADE.md.

### #12 — reproducible GNOME + KDE Plasma coexistence

[Design reproducible GNOME + KDE Plasma desktop environments](https://github.com/wojko6/fedora-workstation-setup/issues/12)

GNOME remains canonical. KDE Plasma is an optional future session, not a
replacement baseline.

The first KDE phase must avoid changing several major variables at once.
Promotion requires validation of:

- GNOME -> KDE -> GNOME session switching;
- rollback to the accepted GNOME state;
- XDG portals;
- MIME/default applications;
- keyring/KWallet interaction;
- autostart behavior;
- Wayland;
- Tailscale/networking;
- audio and Bluetooth;
- removable storage;
- reproducible KDE configuration capture/restore;
- full repository verification.

## LATER / CONDITIONAL

### #16 — LUKS during a controlled reinstall or restore

[Plan LUKS introduction for a future controlled reinstall or restore](https://github.com/wojko6/fedora-workstation-setup/issues/16)

The current accepted Btrfs installation is not claimed to be fully encrypted.

Preferred path:

~~~text
clean-room design
  ↓
LUKS + Btrfs layout validation
  ↓
recovery-key / backup design
  ↓
boot + initramfs + Secure Boot/NVIDIA validation
  ↓
future scheduled reinstall / restore
~~~

Risky in-place conversion remains out of scope.

### #15 — VSCodium localization scope decision

[Evaluate whether VSCodium localization should enter project scope](https://github.com/wojko6/fedora-workstation-setup/issues/15)

This is an investigation, not a commitment to maintain another localization
layer. Remaining intentionally deferred is an acceptable outcome if the
maintenance cost or ownership boundaries do not justify repository-managed
localization.

## Relationship to broader engineering ideas

Longer-horizon concepts such as a workstation-wide drift detector, upgrade
readiness engine, Btrfs safe-change workflow, automated disaster-recovery drills
and a health dashboard are tracked in the separate engineering-ideas incubator.

They should be promoted into this repository only when they become bounded
implementation work for the Fedora workstation.

## Promotion gates

A roadmap item enters the accepted desired state only when the relevant gates
pass.

### Repository gate

- static validation clean;
- repository consistency clean;
- security fixtures clean;
- no unresolved secret/publication findings.

### Feature-specific gate

- the issue's dedicated acceptance criteria pass;
- rollback is tested where relevant;
- version/source/provenance expectations are explicit.

### Clean-room gate

Required when the change materially affects restore behavior, Fedora/GNOME major
version, boot/storage layout, desktop-environment architecture or other
high-impact recovery assumptions.

### Physical acceptance gate

After any required session restart or reboot:

~~~bash
bash scripts/verify.sh
~~~

The accepted physical target must return:

~~~text
WARN=0
FAIL=0
VERIFY_RC=0
~~~

The absolute PASS count may legitimately change as the verifier evolves.

## Queue discipline

Do not implement every open issue simultaneously.

~~~text
1-2 active implementation-heavy items
        ↓
validation
        ↓
accepted checkpoint
        ↓
next item
~~~

Recurring maintenance such as Issue #14 may continue alongside one bounded
implementation item.

## Tracking

- [Issue #17 — umbrella roadmap tracker](https://github.com/wojko6/fedora-workstation-setup/issues/17)
- [PROJECT-STATUS.md](PROJECT-STATUS.md) — currently accepted state
- [docs/UPGRADE.md](docs/UPGRADE.md) — major Fedora upgrade lifecycle
- [docs/DISASTER-RECOVERY.md](docs/DISASTER-RECOVERY.md) — DR architecture
- [docs/DISASTER-RECOVERY-RUNBOOK.md](docs/DISASTER-RECOVERY-RUNBOOK.md) — total-failure recovery
- [docs/LOCALIZATION-STATUS.md](docs/LOCALIZATION-STATUS.md) — localization scope
