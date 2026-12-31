# Project Status

> **2026-12-20 — latest recorded file-manager checkpoint (documentation only):** OpenXplorer Fedora R5 (`openxplorer-native-2.1.6-1.r5.fc45.x86_64`) is the reported local installation and remains in maintenance. Cargo check, packaging and bounded visual/startup acceptance were recorded. Full regression was waived for this checkpoint; R5 file operations and rollback remain NOT_TESTED, source-to-package provenance HOLD. This is not a new verification or general deployment. Fedora 44/GNOME 50.5 remains the last accepted reproducible restore; Fedora 45/KDE restore and deployment HOLD. R4.2 and R3 records below remain historical; upstream 2.1.10 is not a claim of local installation.

> **2026-12-13 workstation checkpoint (operator-reported; documentation only):** OpenXplorer Fedora R4.2 local RPM installation is confirmed and the bounded context-menu acceptance passed; the optional merged menu is off by default, and the classic and compact variants were separately checked in LAB. Operator closed development in MAINTENANCE. R4.2 rollback, Meta+E and pinned icon have no separate confirmation. The December 7 R3 migration and tests retain their historical scope. Graphite Desktop is deferred; Finder remains discontinued. Fedora 45/KDE clean-room restore and general DEPLOYMENT_GATE remain HOLD. No installer or source release promotion.

> **2026-12-07 workstation checkpoint (operator-reported, bounded local acceptance):** OpenXplorer 2.0.29 Fedora r3 is locally installed and maintained. The later directory-handler and Meta+E migration passed 5/5 operator checks; Graphite Finder was discontinued and removed with an approved local cleanup and passing postcheck. Prior November 30 descriptions of the default handler are historical. The 160/160 laboratory matrix was not repeated during deployment. Shared KDE bus acceptance, full R3.06 and actual r2 rollback launch remain NOT_TESTED. Fedora 45/KDE clean-room restore and general DEPLOYMENT_GATE remain HOLD. No installer or source release promotion. See [December 7 worklog](docs/WORKLOG-2026-12-07.md).

> **2026-11-30 OpenXplorer LAB session closeout (operator-reported):** GF.UI.01D Release PASS, 81 tests/4,887 model cases; GF.03B.7 complete 2,922-key audit, GF.03B.8 all seven REVIEW resolved and GF.03B.9 operator 8/8 bounded GUI acceptance. GF.03B.8 safe-local is accepted baseline. GF.04A read-only PASS, GF.04B packaging 17/17 PASS; real bus/single instance, portal, Trash/remote, rollback and benchmark NOT_TESTED. GF.04C NOT_STARTED. Graphite Qt SIGSEGV unresolved, V0 runtime PASS, diagnostics deferred. Finder default, Breeze, Union LAB-only and Fedora 45/KDE restore/deployment HOLD unchanged. [Dated worklog](docs/WORKLOG-2026-11-30.md).

> **2026-11-28 browser efficiency checkpoint (operator-reported):** Brave Origin / Mesa Freeworld local configuration retained, PASS_WITH_REVIEW. Manual discard saved 126 MiB median PSS; H.264 4K60 CPU reduction 90.48%, VP9 94.52% (existing VP9 support; decoder confirmed in repeat). HEVC Main/Main10 hardware playback PASS; ChatGPT usability accepted. GPU sandbox, Yama and ANGLE remain open review; stock MPEG-2/JPEG fallback available. Rollback preview PASS, not executed. [Lab report](docs/labs/browsers/results/2026-11-28-brave-origin-efficiency.md). No installer/default-browser change or Fedora 45/KDE restore promotion.

> **2026-11-26 operator-reported runtime checkpoint:** logrotate duplicate RPM rules resolved with backup, privileged debug and normal oneshot success; seven infrastructure services active and zero failed system units. Finder G2.6-D rejected; Blur restored false. Isolated Codex/Craft access tests 8/8 PASS and Ollama GPU smoke PASS; Task Router remains a design. No Fedora 45/KDE clean-room restore or production agent deployment. [Dated worklog](docs/WORKLOG-2026-11-26.md).

> **2026-11-30 installer source-state refresh:** [PR #70](https://github.com/wojko6/fedora-workstation-setup/pull/70) is still OPEN/DRAFT, HEAD `a27cc90ed33d58260f0e6336760ac34efe098fd1`, [Static checks](https://github.com/wojko6/fedora-workstation-setup/actions/runs/45781514263) PASS; GitHub reported not mergeable. Resolve integration conflict in a separately reviewed change; physical replay and restore remain HOLD. No installer changes in this docs PR.

> **2026-11-26 source-state reconciliation (historical, not a runtime test):** installer preflight/check-mode [issue #31](https://github.com/wojko6/fedora-workstation-setup/issues/31) remains open. [PR #70](https://github.com/wojko6/fedora-workstation-setup/pull/70) is OPEN/DRAFT, HEAD `3340d9fd664bc747463ffbc3cfa7cd85fbf3d9a1`; [Static checks run 45628171780](https://github.com/wojko6/fedora-workstation-setup/actions/runs/45628171780) completed successfully on that exact HEAD. The candidate is not on `main`; review, Fedora 44/GNOME clean-room replay and physical acceptance remain pending. Do not use the candidate's `--check` instructions as an installed `main` capability. Historical Fedora 44/GNOME 50.5 restore evidence is unchanged; Fedora 45/KDE restore and deployment remain HOLD.

> **2026-11-21 repository issue/PR reconciliation (source-only):** [PR #57](https://github.com/wojko6/fedora-workstation-setup/pull/57) was **merged into `main` on 2026-11-21** (commit `26e9ed4`), preserving dated SDDM/KScreenLocker and Finder v0.1 evidence without reverting Finder v1.9. PRs [#67](https://github.com/wojko6/fedora-workstation-setup/pull/67) and [#9](https://github.com/wojko6/fedora-workstation-setup/pull/9) were closed unmerged as superseded. Issue [#15](https://github.com/wojko6/fedora-workstation-setup/issues/15) is closed **not planned** (no user-local VSCodium translation overlays); [#27](https://github.com/wojko6/fedora-workstation-setup/issues/27) and [#28](https://github.com/wojko6/fedora-workstation-setup/issues/28) are completed and reflected in umbrella [#17](https://github.com/wojko6/fedora-workstation-setup/issues/17). Active recovery/restore constraints remain tracked in [#12](https://github.com/wojko6/fedora-workstation-setup/issues/12), [#13](https://github.com/wojko6/fedora-workstation-setup/issues/13), [#32](https://github.com/wojko6/fedora-workstation-setup/issues/32) and NVIDIA/KScreenLocker follow-up [#51](https://github.com/wojko6/fedora-workstation-setup/issues/51); [#14](https://github.com/wojko6/fedora-workstation-setup/issues/14) remains recurring and [#50](https://github.com/wojko6/fedora-workstation-setup/issues/50) is long-term design. Historical Nov 20 PR status below remains **a dated snapshot**, not the current state. **No new physical test or workstation operation; Fedora 45/KDE clean-room restore remains HOLD.**

> **2026-11-21 Krema Graphite Fan Stack lab checkpoint (operator-reported):** The active production dock remains the isolated **Krema Graphite Animation v0.1** executable, not any Fan Stack pilot. Native Fan Stack **v0.5** opened but was offset/clipped; **v0.6** passed QML/build checks and started yet did not open (functional FAIL); **v0.7** recorded launcher click/match and visible popup (bounded functional PASS) but remained misaligned; **v0.8** looked better aligned in a screenshot, but the test harness aborted during diagnostics with `pilot: unbound variable` before automatic restoration (**AUTO_RESTORE_FAIL**). The operator then manually stopped the pilot, restarted the production user service, and confirmed `active`, the expected Graphite v0.1 executable, and **one** Krema process (**MANUAL_RESTORE=PASS**). v0.8 interaction completeness, repeatability, automatic rollback, long-run stability and installation remain **UNVERIFIED/HOLD**. `KREMA_GRAPHITE_V01=ACTIVE`; `FAN_STACK_V08=LAB_ONLY`; `AUTO_RESTORE_FIX=REQUIRED`. These bounded desktop checks do **not** promote the Fedora 45/KDE clean-room restore baseline.

> **2026-11-20 documentation status reconciliation:** [PR #58](https://github.com/wojko6/fedora-workstation-setup/pull/58) was **merged on 2026-11-16 into `feature/fedora45-kde-graphite-restore`, not `main`**. [PR #57](https://github.com/wojko6/fedora-workstation-setup/pull/57) remains **OPEN/DRAFT and unmerged**. The dated 2026-11-15 reconciliation below is a **historical snapshot** and its then-pending PR #58 wording is not current. The separate operator-confirmed [2026-11-16 Finder v1.9 deployment report](docs/finder-kde-lab-deployment-2026-11-16.md) supersedes the Nov 15 Finder-default HOLD for user directories, `gio open` / `xdg-open`, and `Meta+E` in its tested scope only. Post-relogin persistence, remaining portal flows, A6588.1 dialog audit, extended runtime checks and **Fedora 45/KDE clean-room restore remain OPEN/HOLD**; the Fedora 44/GNOME reproducible baseline remains historical and unpromoted. This reconciliation is **documentation only**, not a new workstation test or promotion.

> **2026-11-16 application update:** the operator confirmed Finder KDE LAB v1.9 as the **GIO default handler for user directories**, successful `gio open` and `xdg-open` dispatch, four bounded file-operation test groups, Polish UI v0.5, and Krema task grouping using the separate `org.brhett.finder.desktop` alias. The stock Dolphin RPM was retained. **This supersedes the Nov 15 *application-default HOLD* statement only; `Meta+E` now launches Finder (operator-confirmed); portal app-ID registration now passes a bounded D-Bus and launch-log retest; post-relogin persistence, other portal workflows, long-run validation and the Fedora 45/KDE clean-room restore are still open.** The previously accepted Fedora 44/GNOME reproducible baseline is unchanged. See [dated deployment report](docs/finder-kde-lab-deployment-2026-11-16.md) and [worklog](docs/WORKLOG-2026-11-16.md). Krema 0.13.0 Polish KI18n catalog (268 entries) was [installed user-locally](docs/krema-polish-localization-2026-11-16.md), passed catalog integrity checks, and the operator confirmed a working Polish UI. This is bounded runtime acceptance rather than exhaustive per-string coverage.


> **Documentation reconciliation (2026-11-15; source review only):** The newest
> recorded **physical Fedora 45/KDE** post-upgrade acceptance remains the
> operator-reported [2026-11-10 checkpoint](docs/WORKLOG-2026-11-10.md), not a
> new November 15 host measurement. [Finder Graphite worklogs for Nov 13/14](docs/WORKLOG-2026-11-14.md)
> are published through [merged PR #59](https://github.com/wojko6/fedora-workstation-setup/pull/59);
> A6588.1 dialog/process ownership review is unfinished, and neither the
> default Finder nor a reproducible KDE restore has been promoted.
> [Fedora-only coding-agent documentation #53](https://github.com/wojko6/fedora-workstation-setup/pull/53)
> and the [Tailscale firewalld verifier correction #20](https://github.com/wojko6/fedora-workstation-setup/pull/20)
> are source-merged, not evidence of a new workstation deployment.
> Separate [Draft #57](https://github.com/wojko6/fedora-workstation-setup/pull/57)
> and [Draft #58](https://github.com/wojko6/fedora-workstation-setup/pull/58)
> remain unmerged; #58 targets a restore-design branch rather than `main`.
> **Last accepted reproducible baseline: Fedora 44/GNOME 50.5 (historical);
> Fedora 45 KDE clean-room restore: HOLD.**
> [Reconciliation details](docs/audits/2026-11-15-documentation-consistency.md).

**Status (2026-11-10):** Physical workstation upgraded to **Fedora 45 / KDE Plasma 6.8.2 / NVIDIA 620.70.06**; bounded boot, display, telemetry, VirtualBox firmware and S3 resume checks passed. One NVIDIA memory allocation warning remains under observation. **Fedora 45 clean-room and complete desired-state promotion remain HOLD.**

**Running host:** Fedora 45 · KDE Plasma 6.8.2 · Wayland · kernel 7.3.3-300.fc45.x86_64  
**Last accepted reproducible restore baseline (historical):** Fedora 44 · GNOME Shell 50.5 · Wayland

**Validation environments:** Oracle VirtualBox clean-room VM and physical Lenovo Legion 5 15ACH6H

## 2026-11-12 — OpenNOW 1.0.5 Polish AppImage (local application acceptance)

A custom OpenNOW v1.0.5 Polish AppImage for Fedora 45/KDE/Wayland was built in an isolated lab from upstream commit `a9de957a5902c54186e9d4b44b1562f0b6beb951`. **4,180/4,180** localization keys match; the final candidate contains **nine** catalog changes plus a QML FPS Auto selector correction preserving `AUTO`/`fps=0` internally and **Automatycznie** visually. The operator reported **Qt/Rust build PASS**, **CI unit tests PASS**, **Wayland smoke PASS**, and confirmed the updated Polish-only AppImage launches from Krema. The official OpenNOW remained unchanged; no backup was made at the operator's request. **19** contextual localization items, one anomalous upstream fragment and a separately instrumented extended streaming test remain open. This app-only result does **not** promote the Fedora 45/KDE reproducible restore baseline. See [technical record](docs/opennow-pl-1.0.5-2026-11-12.md) and [worklog](docs/WORKLOG-2026-11-12.md).

## 2026-11-11 — native AppBay / Krema launchpad (user-interface checkpoint)

The operator confirmed a macOS-like native **Plasma AppBay** grid running under `plasmashell` on Fedora 45 / KDE Plasma 6.8.2 / Wayland. A local `Kicker.RootModel.onRefreshed` handler rebuilt the full initial grid after a controlled Plasma reload (log: `root=13 source=154 grid=154`). Search, page navigation, `Esc` and native activation through the already pinned **Krema** launcher were visibly validated. The dock launcher now invokes the existing widget action via D-Bus rather than launching `plasmawindowed`; the registered applet ID **100** is installation-specific, not a portable restore pin. The extra compact icon was hidden without removing the applet, and AppBay's Favorites dock was disabled. There was no measured 180 FPS or clean-room KDE restore. See [the detailed AppBay integration record](docs/kde-appbay-krema-launchpad-2026-11-11.md) and [November 11 worklog](docs/WORKLOG-2026-11-11.md). `APPBAY_KREMA_NATIVE_UI=PASS_BOUNDED`; `FEDORA45_REPRODUCIBLE_RESTORE_BASELINE=HOLD`.

## 2026-11-10 — physical Fedora 45 migration (bounded operational acceptance)

The operator reported a successfully completed controlled Fedora 44 → **45 offline upgrade** and active KDE Plasma 6.8.2/Wayland on the Lenovo Legion 5 with **NVIDIA 620.70.06 Open Kernel Module**. The new Fedora 45 kernel was **7.3.3-300.fc45.x86_64**; the external DisplayPort monitor and dock operated after reboot. Previously pinned Fedora 44 NVIDIA 610.57.04 versionlocks are historical and were removed for this migration, not silently retained. See [the dated migration worklog](docs/WORKLOG-2026-11-10.md).

Before the transition, separate Btrfs snapshots, a new local restic snapshot and earlier independent external backups were preserved. Structural and bounded sample integrity checks passed; **a full off-host/bare-metal restore was not attempted**. The project has **not** rerun its Fedora 44/GNOME 50.5 full verifier or clean-room install against the new Fedora 45/KDE host. In particular, the historical `PASS=277 WARN=0 FAIL=0 SKIP=0` aggregate below **must not be presented as Fedora 45 validation**.

A real **deep/S3 suspend/resume** returned to the KDE session, with NVIDIA suspend/resume systemd units completing and the external DisplayPort monitor remaining enabled. One `NV_ERR_NO_MEMORY` allocation warning appeared immediately before suspend; no other NVIDIA Xid or matching SELinux AVC was found in the inspected interval. `SUSPEND_RESUME=PASS_WITH_WARNING`, not a multi-cycle regression certification.

The existing ASUS syslog-ng feed was made visible in Loki/Grafana by a new, ACL-restricted Alloy router-log file source. Query-time checks showed **66 router entries** and an existing Pi-hole log-volume chart of approximately **17.2k entries** in the selected period. These are bounded query/UI observations, not durability or completeness guarantees; **router-side production configuration was not modified**.

VirtualBox 7.2.22 loaded all three host kernel modules; a test VM reached EFI firmware, but a near-empty VDI had no bootable operating system. A KDE-only XDG autostart override (`Hidden=true`) disabled the unsupported IMSettings starter, leaving **zero failed user units** in the checked session. A subsequent normal login should verify persistence.

**Decision:** `FEDORA45_PHYSICAL_HOST=PASS_BOUNDED`; `FEDORA45_REPRODUCIBLE_RESTORE_BASELINE=HOLD`; no rollback indicated by present evidence, but preserve pre-upgrade recovery sets and monitor the NVIDIA warning. Historical October and early-November HOLD entries below remain time-scoped evidence.

## Objective

This repository defines a reproducible desired state for a Fedora workstation. The goal is to rebuild the workstation after a clean Fedora installation without restoring an opaque system image and without storing private user data in Git.

## Validation results

The restore workflow was exercised against a clean Fedora 44 virtual machine and verified after the guest was fully updated to GNOME Shell 50.4.

Clean-room VM result:

```text
PASS=147 WARN=0 FAIL=0 SKIP=8
```

The eight `SKIP` results are intentional environment-specific exclusions rather than unresolved warnings.

After the 2026-10-01 DING lifecycle acceptance and reconciliation of incidental Dhruva/Space Bar desired-state drift, the physical-workstation verifier completed with:

```text
PASS=277 WARN=0 FAIL=0 SKIP=0
VERIFY_RC=0
```

This is the last fully accepted **historical** Fedora 44 / GNOME 50.5 physical-host aggregate, not a Fedora 45/KDE full verification. It includes ArcMenu v74 / 70.0 with its exact-version gettext-domain binding fix, GSConnect v73 and ddterm v73 localization, the fully accepted Clipboard Indicator v71 64-entry completion, DING v99 in the managed system scope with its complete Polish desktop menu and `Monitor systemu` integration, Helium 0.18.1.1 / Chromium 154.0.8037.57 with strict 36-entry DataPack verification, the dedicated `workstation-tailscale` DROP policy, D-H1 trusted-firewall controls, D-H2/D-H3 explicit fail-closed security verification, deterministic whole-tree integrity verification for all 21 enabled per-user GNOME extensions, and an independent exact managed-tree hash for DING. Ptyxis 50.1 remains fully physically accepted from the 2026-09-24 audit cycle. Bluetooth Battery Meter v49 remains both the active runtime and reproducible restore pin, and the private GNOME Weather custom location remains reproducibly verified through libgweather without publishing its identifying data. No warnings, failures, or environment skips remain in the physical acceptance run.

## 2026-11-07 — Mac Tahoe Polish localization and safe-update inventory (KDE operating pilot)

At this **2026-11-07 historical checkpoint**, the operator confirmed **Fedora 44 / KDE Plasma 6.8.2 / Wayland** as the then-current desktop. Two independently installed user-level Polish catalogs are visually accepted: **B291 Global Menu (54 messages)** and **B292 Tahoe Launcher (45 messages)**, both with archived editable `.po`, working `.mo`, SHA-256 fingerprints and an opt-in no-`sudo` restore script. No desktop configuration, graphics stack, NVIDIA driver or KDE layout was changed. [B291/B292 restore](localization/kde-tahoe/README.md).

Read-only package inventory showed **10 DNF5 NVIDIA 610.57.04 versionlocks** and no Fedora 45 or `nv620-lab` repository in the enabled Fedora 44 host listing. Available updates included NVIDIA 615.78.08, KWin 6.8.2-3, Mesa 26.2.6, kernel components, LibreOffice, browsers and utilities. The bounded DNF5 `--assumeno` simulation proposed **9 tool updates and one added dependency (`python3-filelock`)**, no package removals, no GPU/kernel changes. No RPM transaction occurred. `flatpak remote-ls --updates` listed four candidates (Telegram, Extension Manager, NVIDIA 610 Flatpak runtime, Breeze GTK theme); none was installed. See [worklog 2026-11-07](docs/WORKLOG-2026-11-07.md).

**End-of-day decision:** defer actual package changes to a separately approved session on **2026-11-08**. Full `dnf5 upgrade`, NVIDIA/KWin/Mesa/kernel, Fedora 45, and upstream Tahoe theme changes remain **HOLD**. An up-to-date dry run must be reviewed before any selective update. The accepted Fedora 44 / GNOME 50.5 desired-state baseline and the last fully accepted `PASS=277 WARN=0 FAIL=0 SKIP=0` aggregate are **not updated or revalidated** by this KDE observation. Existing issues #12/#14/#51 remain the applicable trackers; no additional issue is needed.

## 2026-11-04 — physical KDE operating observation and Fedora 45 HOLD

The operator reported Fedora 44 running **KDE Plasma 6.8.2 / Wayland** with NVIDIA **610.57.04** still pinned by ten versionlocks. An earlier monitor-after-resume defect improved following the separately reported NVIDIA VRAM temporary-file configuration (`/var/tmp`); that bounded recovery is not full suspend/resume certification. A later `mokutil` check showed **SecureBoot disabled**, in contrast with earlier checkpoint observations; the cause and timing are not established and no BIOS/firmware change is implied here.

[Fedora 45 / NVIDIA 620 preflight B1–B8](docs/upgrade-preflights/2026-11-04-fedora45-nvidia620.md) found a local 16-RPM set for 620.70.06 and a separate candidate solver with 615.78.08; the full Fedora 45+620 B9 solver **was not run**. `FEDORA_UPGRADE_STARTED=NO`, `INSTALLATION_GATE=HOLD`. This does not supersede the accepted Fedora 44/GNOME 50.5 reproducible baseline, the earlier KDE screen-lock findings, or the need for full KDE/DP/resume acceptance and independent target-release restore.

## 2026-10-13 repeat NVIDIA update regression — operational recovery, not final acceptance

On 2026-10-13, DNF5 history transaction **118** replaced the manually
recovered NVIDIA **610.57.04** stack with **615.71.09** and installed kernel
**7.2.9-201**. No NVIDIA version lock had been set. After another failed
display/suspend recovery, selected previous-boot logs showed a
`nvidia-modeset` `Lost display notification` warning, KWin inhibitor
timeout, and `PM: suspend entry (deep)` without a matching normal exit
in the inspected excerpt. The subsequent reboot was observed; the precise
failure stage and exclusive driver causation remain unproven.

The operator reverified **12** archived NVIDIA 610 Fedora 44 RPMs, confirmed
a DNF5 `--assumeno downgrade --allowerasing` transaction of **12 NVIDIA
downgrades plus removal of only the conflicting 615 kernel-specific kmod**,
then completed that transaction. The default boot kernel was deliberately
returned to **7.2.9-200** with its already-built **610.57.04** module.
Following restart, live `nvidia-smi` and the kernel NVIDIA module both
reported **610.57.04**; KDE / Wayland was available with no failed
system/user units in the observed checkpoint.

A KDE-controlled monitor-off/on test passed, followed by **one** explicit
`deep` sleep/resume cycle: `PM: suspend entry (deep)` at **12:25:57**
and `PM: suspend exit` at **12:26:40**. Systemd confirmed successful return.
Ten DNF5 NVIDIA **610.57.04** version locks were then verified;
`installonly_limit` was changed from 3 to **5**,
`protect_running_kernel=1` remained enabled, and `/boot` had
**997 MB free** out of 2.0 GB. Retaining five kernels does **not**
indefinitely protect a specific old kernel or guarantee newer kernels
will build against the locked driver.

**Acceptance boundary:** this is a successful bounded operational recovery,
**not** proof of long-term stability, isolated root cause or a fix for
the 2026-10-11 repeatable KDE screen-lock `kscreenlocker_greet` SIGSEGV.
The October 13 operator log excerpt did not specifically test the greeter;
KDE Issue #51 / upstream Bug #526934 stay open. No new
GNOME/KDE clean-room promotion or full physical-verifier acceptance is
claimed; the accepted Fedora 44 / GNOME 50.5 baseline and historical
`PASS=277 WARN=0 FAIL=0 SKIP=0` remain unchanged.

See [worklog 2026-10-13](docs/WORKLOG-2026-10-13.md) and
[incident report](docs/incidents/2026-10-13-nvidia-615-resume-regression.md).

## 2026-10-11 NVIDIA downgrade and KDE screen-lock regression (partial mitigation; open)

After severe suspend/resume black-screen failures in the KDE Wayland pilot
with NVIDIA 615.71.09, the physical Fedora 44 Lenovo Legion 5 was
**manually downgraded to NVIDIA Open 610.57.04** from verified, signed
RPM Fusion Fedora 44 RPMs. A 12-package 615 recovery set and three cached
kernel-specific 615 kmod RPMs were backed up and checked locally outside Git.
The initial automated approach failed before any RPM transaction because of
invalid DNF5 option ordering; after recovery of the unchanged 615 installation,
the actual interactive TTY downgrade completed successfully. The faulty
automation script was disabled and has **not** been accepted as a runbook.

After reboot, `nvidia-smi` reported NVIDIA-SMI/KMD **610.57.04**,
`modinfo` reported signed `610.57.04` with `Dual MIT/GPL` license,
and KDE / Wayland, KWin/Plasma, NetworkManager and Tailscale were operational.
The active sleep selection was `s2idle [deep]`. Two supervised deep/RTC
suspend cycles returned to a usable desktop:

- **12:17:14** `PM: suspend entry (deep)` → **12:17:53**
  `PM: suspend exit`;
- **12:31:50** `PM: suspend entry (deep)` → **12:33:57**
  `PM: suspend exit`.

**Critical residual defect:** in **both** cycles the KDE
`kscreenlocker_greet` process crashed with SIGSEGV a few seconds after
the kernel resumed (12:17:59 and 12:34:03). Each failure mapped to
`libPlasmaQuick.so.6.7.5` at relative offset `0x36fe1`, symbol
`PlasmaQuick::SharedQmlEngine::rootObject() const`; KWin restarted the
lock greeter. Numerous Qt applications reported
`There are no outputs - creating placeholder screen` during the
display-output reinitialization. A normal `Meta+L` lock/unlock test
passed without a matching new crash. The KDE/Qt `rpm -V` integrity audit
passed, and inspected kernel wake windows did **not** show the previous
615 NVRM/GSP failures.

The workstation is deliberately operated with the **lid closed**, only
an external **DP-2 2560×1440 @ 180 Hz** display enabled, and the
internal `eDP-1` disabled. A libddcutil/PowerDevil
`DDCA_EVENT_DISPLAY_CONNECTED` event involved the **internal** eDP
panel; a physical external-DP disconnect is **not** proven. The exact
root cause remains unknown. KScreenLocker 6.7.5 intentionally disables
process dumpability, so no full credential-bearing core dump was collected.
The user submitted [KDE Bug #526934](https://bugs.kde.org/show_bug.cgi?id=526934)
and enabled daily change-only monitoring. The local investigation stays
open under [Issue #51](https://github.com/wojko6/fedora-workstation-setup/issues/51).

**Acceptance boundary:** NVIDIA 610 is a successful operational rollback
and has **2/2 observed successful deep GPU resumes**, but KDE
screen-lock recovery **failed 2/2**; this is **not** final suspend/resume
acceptance. No `s2idle` regression series for 610, no full KDE
coexistence/clean-room restore and no new physical-host verifier aggregate
were accepted. Potential re-upgrade to 615 during future DNF maintenance
has not yet been assessed with a verified version-lock policy. The
canonical GNOME 50.5 desired state and historical
`PASS=277 WARN=0 FAIL=0 SKIP=0` acceptance remain unchanged.
See [docs/WORKLOG-2026-10-11.md](docs/WORKLOG-2026-10-11.md)
and [KDE Bug #526934](https://bugs.kde.org/show_bug.cgi?id=526934).

## 2026-10-10 KDE operational pilot (not desired-state promotion)

KDE Plasma 6.7.5 / Wayland was installed and operated successfully on the
physical Fedora 44 workstation. GNOME remains installed as fallback and
GDM remains the display manager. KWin and Plasma Shell were active; system and
user failed-unit lists were empty after a fresh KDE login. The NVIDIA,
Tailscale, authorized ASUS administrative Wi-Fi access and four dependent
ASUS monitoring/sync user services had successful observed runtime checks.

The 2026-10-10 GNOME fallback attempt **failed** with a blank display /
login loop. Logs show the prior KDE logind session removed while KDE graphical
targets/processes persisted in the user systemd manager. GNOME's
`gnome-session-init-worker` then aborted with **`A graphical session is
already running!`**. The old KDE session was subsequently recovered from TTY3
by terminating the failed logind graphical session and stopping only the stale
KWin/Plasma user services; a fresh Plasma login succeeded. An Xwayland Video
Bridge startup abort was recovered through a targeted service restart.
Twenty-four DrKonqi processor instances timed out during the crash burst;
their failed states were reviewed and reset without deleting journal/coredump
evidence. Final checks reported **zero failed system units and zero failed user
units**. These observations indicate *current KDE recovery*, **not** a proven
fix for GNOME/KDE session switching.

Bounded post-recovery checks also found running GDM, NetworkManager,
Tailscale, Grafana, Blackbox Exporter, ASUS router monitoring and Pi-hole
API tunnel. RouterCloud sync completed successfully, and the latest five
checked collector/import/backup jobs had `Result=success` and
`ExecMainStatus=0`. Data integrity/backup restoration were not validated.
A Brave Origin/standard-Brave normal-mode browsing timeout remains deferred;
an additional standard Brave RPM was installed by explicit local operator
choice during diagnosis. GDM auto-login was disabled during recovery, with
its original configuration backed up. A recurring AK820 keyboard boot
enumeration issue was narrowed to a rear USB path containing an intermediate
Genesys Logic hub. The keyboard currently works on a separate side port,
but cold-boot regression testing remains pending.

**Acceptance boundary:** The GNOME login/session-switching fallback criterion
is currently **FAILED**. Issue #12's full GNOME/KDE coexistence,
rollback, portal/keyring/audio and reproducible KDE restore validation has
not yet completed. The existing accepted GNOME desired-state and historical
full-verifier results are **not** reclassified as KDE verification.
See [docs/WORKLOG-2026-10-10.md](docs/WORKLOG-2026-10-10.md).
Localization review is deferred to the next Fedora/KDE release cycle.

## 2026-10-10 suspend/resume regression (open blocker)

After the recovered KDE session, the physical Lenovo Legion 5
experienced black screens on **both displays** after attempting to
wake from suspend and required a hard reset. The previous boot's
system log reached `PM: suspend entry (deep)` at **14:54:04**
and NVIDIA open-kernel-module 615.71.09
`Lost display notification` warning at **14:54:07**.
`nvidia-suspend.service` was skipped by an execution condition,
which is not inherently a failure in the NVIDIA open-module
automatic notifier path; loaded module parameters remain to be
checked. No successful resume was observed and the root cause
is **unconfirmed**. A supervised nonpersistent switch to `s2idle` followed by
`rtcwake -m mem -s 45` produced a successful kernel
`PM: suspend entry (s2idle)` at 15:30:27 and
`PM: suspend exit` at 15:31:15. The operator confirmed both screens
and KDE resumed. Subsequent checks reported `active` for NetworkManager,
Tailscale, Grafana, ASUS router monitoring and Pi-hole API tunnel, plus
zero failed system and user services. **One s2idle suspend/resume test
passed; deep remains failed.** This is a temporary sysfs selection
and resets at reboot. Repeatability and root cause remain unverified;
KDE power-management acceptance is pending. See the 2026-10-10 worklog.

## 2026-10-01 localization and restore completion

The final 2026-10-01 audit closed the remaining accepted Polish localization and restore-policy gaps. Current managed completion counts are Caffeine v60 = 5, ArcMenu v74 = 1, GSConnect v73 = 22, Tiling Shell v76 / 17.3 = 17, Blur my Shell v72 = 62, Vitals v85 = 134, and AppIndicator v64 = 7.

Ptyxis 50.1 also manages its Polish main desktop GenericName and Comment metadata. Nine audited RPM application-menu launchers are reconstructed deterministically with reviewed Polish metadata.

The restore path includes GeForce NOW, the pinned GNOME/GTK Theme Switcher, and the deterministic desktop policy: ASUS SSH when private configuration exists, Steam, Brave Origin, and GeForce NOW as physical launchers, with Home and Trash supplied by DING. VMware remains intentionally outside the clean-restore desired state.

Manual timestamped audit backups were preserved outside active extension trees before regenerating extensions-tree-lock.tsv, so the accepted hashes represent reproducible managed state.

Final direct physical-host verification: PASS=277 WARN=0 FAIL=0 SKIP=0, VERIFY_RC=0.

## 2026-10-01 DING v99 managed-system acceptance

A recurring lifecycle failure was traced to GNOME Shell's normal per-user extension update path replacing repository-managed DING customizations with pristine upstream v99 bytes. The accepted design moves only DING to the system data path under `/usr/local/share/gnome-shell/extensions/`; all other extensions remain per-user.

The managed builder verifies the exact official v99 archive SHA-256, pristine metadata/menu/catalog fingerprints, the repository Polish catalog and exact System Monitor patch, compiles schemas, normalizes system-scope permissions before hashing, and produces deterministic tree SHA-256 `08a0c6e4ecb72c8e4693134c061cedfc88090054c98179de3dfd2fac2669a714`. Migration removes the old per-user DING copy and any pending per-user DING update, preserves rollback backups, restores SELinux labels, and requires a GNOME logout/login before runtime-path acceptance.

Post-login validation confirmed DING v99 is `ACTIVE` from the managed-system path, the per-user and pending-update copies are absent, the Polish desktop menu and `Monitor systemu` action are present, and the full physical verifier completed at `PASS=266 WARN=0 FAIL=0 SKIP=0`, `VERIFY_RC=0`.

## 2026-09-26 localization acceptance

Physical inspection exposed an untranslated User Themes v79 preferences UI. The accepted remediation uses an exact-version gettext source patch for `Themes` and `Default`, a minimal Polish catalog, and a metadata patch for the extension display name and description. The final User Themes tree SHA-256 is `fe416a5c49f9ecdb00a2758a4f552feba34d69a61a55eb9b545d8f7ffe627414`.

A separate selective display-name pass localized ten descriptive extension names while intentionally preserving project/brand names such as ArcMenu, GSConnect, Dhruva, Vitals, ddterm, and Tiling Shell. Each managed `metadata.json` is version/fingerprint pinned and accepted only in pristine or exact repository-managed form.

During physical validation, Extension Manager briefly failed to list extensions because the GNOME Shell Extensions D-Bus peer disconnected. All modified JSON remained valid. A subsequent comparison showed the translated names on disk while `gnome-extensions info` still exposed cached English metadata. A full GNOME session logout/login reloaded the metadata and the Polish names were visually confirmed.

The same acceptance cycle restored two unrelated incidental runtime drifts instead of promoting them: Space Bar `application-styles` was restored to the accepted repository CSS and an extra `org.gnome.Settings.desktop` item was removed from the Dhruva dock state.

Final physical acceptance:

```text
PASS=258 WARN=0 FAIL=0 SKIP=0
VERIFY_RC=0
```

All 21 enabled per-user extension trees match the accepted user integrity lock, and DING v99 independently matches the managed-system tree lock in this final state.

## Current desired state

The physical-host desired state includes:

- required RPM packages and external repositories;
- Tailscale package and `tailscaled` service state;
- dedicated `workstation-tailscale` firewalld exact-state policy for `tailscale0` (`DROP`, no services or broad explicit ports, no forwarding/masquerade, plus at most one source-restricted TCP collector rich rule derived from the private ASUS Edge syslog-ng configuration);
- disabled LLMNR and disabled GNOME/GVfs WS-Discovery;
- `kernel.kptr_restrict=1` in persistent and runtime state;
- Secure Boot enabled with a signed NVIDIA kernel module;
- reproducible DDC/CI support for external-monitor brightness control;
- required GNOME extensions installed and `ACTIVE`;
- compiled extension schemas where required;
- curated GNOME desired state and Dhruva dock state;
- reviewed GNOME Weather custom-location state restored through libgweather serialization;
- Wi-Fi persisted to the dedicated firewalld `workstation-kdeconnect` zone and the active interface attached to the same zone;
- GSConnect D-Bus integration and KDE Connect firewalld service;
- repository-managed Polish localization verification;
- extension version pinning and drift detection;
- fail-closed source locking for enabled per-user extensions, including SHA-256 pins for EGO archives and an exact GitHub commit pin for Dhruva;
- deterministic whole-tree SHA-256 integrity locks for all 21 enabled per-user extensions, with same-version drift detection and restore enforcement;
- DING v99 installed as a root-owned managed-system extension under `/usr/local/share/gnome-shell/extensions/ding@rastersoft.com`, built from the exact audited EGO archive, normalized for system-scope permissions, pinned to managed-tree SHA-256 `08a0c6e4ecb72c8e4693134c061cedfc88090054c98179de3dfd2fac2669a714`, with per-user and pending-update copies required absent;
- `gnome-system-monitor` as an explicit RPM desired-state dependency;
- strict JSON metadata validation for EGO and pinned GitHub extension sources.

NordVPN, gNordVPN-Local, and Freon are intentionally absent from the current desired state. Tailscale remains the supported overlay/VPN component tracked by this repository.

Advanced Media Controller v31 / 6.5 is now a required user extension in desired state. Its exact runtime version and complete Polish localization are version-pinned and verified by repository tooling.

Window List was removed from desired state on 2026-09-19 after the Fedora package was removed. gNordVPN-Local is intentionally out of scope because NordVPN is not installed; Tailscale remains the supported overlay/VPN component tracked by this repository.

Authentication state, network identities, credentials, private signing material, Tailscale node identity, and other private state remain intentionally outside Git.

## GNOME extension compatibility refresh — 2026-09-17

A controlled extension refresh was audited on the physical Fedora 44 / GNOME 50.4 workstation before the candidate set was promoted into desired state.

ArcMenu, Bluetooth Battery Meter, Caffeine, GSConnect, Tiling Shell, and User Themes remain in the continuing desired state from that refresh. Freon also passed the compatibility test but was subsequently removed by design. Media Controls was removed because the installed release did not declare GNOME 50 compatibility. Dash2Dock Animated was removed because Dhruva is the canonical dock and running both produced duplicate docks.

Advanced Media Controller v31 / 6.5 was added later after physical compatibility and localization testing.

GSConnect validation included the shell extension runtime, user D-Bus registration and introspection, and the `kdeconnect` service in the dedicated active Wi-Fi firewalld `workstation-kdeconnect` zone. Phone-side Tailscale split-tunneling policy remains intentionally outside Fedora desired state.

The refresh also corrected reproducibility details discovered by physical testing: extension inventory paths are normalized to `~/.local/...`, inventory rows are deterministic and UUID-deduplicated, legitimate live-state changes were reviewed before acceptance, and extension restore detects version drift rather than accepting any installed copy.

Full details are recorded in `docs/gnome-extension-audit-2026-09-17.md`.

## Recovery Hardening Gate

The Recovery Hardening Gate has been completed.

Completed validation improvements:

- Fedora 44 version preflight validation before system changes
- GNOME Shell 50 major version validation before system changes
- required setup stage fail-closed validation
- deterministic Wi-Fi power-save handling with automatic profile detection
- explicit virtualization handling for environments without physical Wi-Fi devices

The setup pipeline now validates the supported baseline before executing changes and refuses to continue when required stages are missing or unreadable.

Final physical-host verification:

```text
PASS=236 WARN=0 FAIL=0 SKIP=0
VERIFY_RC=0
```

## Security validation

The physical workstation security review established and validated the following controls:

- systemd-resolved LLMNR disabled globally;
- GNOME/GVfs WS-Discovery disabled while required mDNS remains available;
- `kernel.kptr_restrict=1` persistent and active;
- Wi-Fi persistently assigned to the dedicated firewalld `workstation-kdeconnect` zone with trusted-UUID gating and exact-state policy (`dhcpv6-client`, `mdns`, `kdeconnect` only);
- OpenSSH server package absent; `openssh-clients` retained for outbound SSH;
- SELinux enforcing;
- Secure Boot enabled;
- local akmods signing certificate enrolled through MOK;
- NVIDIA kernel module signed and operational under Secure Boot;
- kernel lockdown active in integrity mode;
- controlled package-update workflow retained instead of unattended full-system upgrades;
- explicit live security-posture verification is integrated into the main verifier;
- required desired-state checks are fail-closed, including RPMs, external repositories, Tailscale, Flatpak applications, Wi-Fi/security state, and zero-WARN final acceptance.

A material NVIDIA/akmods update was exercised during validation. The workstation remained operational after the update and reboot, with Secure Boot and the signed NVIDIA path still working.

### Deferred security item

The current Fedora system partition is Btrfs without a LUKS layer. Full-disk encryption is therefore not claimed by this project. A future controlled reinstall/restore is the preferred point to introduce LUKS rather than attempting risky in-place conversion.

## Reproducible Polish GNOME localization

The repository carries localization only where upstream Polish support is missing, incomplete for the tested version, or user-visible strings are not exposed through a usable Polish gettext path.

Repository-managed targets currently include:

- Desktop Icons NG (DING);
- Brightness control using ddcutil;
- Just Another Search Bar;
- Monitor Smart Saver;
- Dhruva;
- Background Logo;
- Browser Switcher;
- GSConnect v73 20-entry managed catalog plus Shell/RunCommand gettext-domain fixes and localized factory RunCommand names;
- Tiling Shell v76 / 17.3 completion overlay;
- Just Perfection v37;
- Spotlight v15 / 2026.15;
- Space Bar v39;
- Bluetooth Battery Meter v46/v49 BudsLink Companion completion overlay;
- Vitals v85 completion;
- ddterm v73 18-entry completion plus metadata description localization;
- Advanced Media Controller v31 / 6.5 full Polish catalog;
- Papers 49.8 completion overlay for Nautilus document properties, annotations, and the empty start page;
- Plymouth offline-update Polish locale persistence in initramfs, physically and visually validated during a real offline-update cycle on 2026-09-22;
- Ptyxis 50.1 complete audited Polish localization covering main-window/menu, terminal/search/inspector/title UI, preferences/profile/shortcut/custom-link/palette resources, dynamic C-generated labels, libadwaita About integration, and GNOME Shell desktop actions.

Dhruva remains the largest localization case: a 393-message gettext catalog, 20 source patches, and generated Polish CLDR metadata for 1907 emoji.

GSConnect v73 was audited against its exact upstream release. The catalog itself has 12 untranslated entries, including the new v73 `Target Device Name` gap, and the missing metadata `gettext-domain` repair remains required for the Shell-side catalog. A post-login visual check on 2026-09-24 exposed two additional unextracted plugin strings, bringing the audited gap set to 14. A subsequent RunCommand audit found that the command-editor GtkBuilder resource omits the GSConnect gettext domain and that five factory command names are stored as English GSettings data rather than gettext strings. The branch now manages 20 catalog entries, patches the process default gettext domain through exact-version `utils/setup.js`, and safely localizes only the five exact factory `name` fields while preserving the command lines. The corrected physical installer/verifier pass completed successfully with all five factory names localized and all RunCommand gettext checks passing. The final GSConnect v73 tree hash is `29bd02e3021fea0146311a623c3cd937dd96b224c41aeb83449d530f3468bffa`.

Tiling Shell v76 / 17.3 was audited against the exact installed version. Fifteen untranslated Polish strings were completed with a minimal version-pinned overlay.

Just Perfection v37 is pinned to the tested extension version and includes repository translation coverage for strings missing from the stale upstream template.

Spotlight v15 / 2026.15 does not ship a localization implementation in the audited upstream release, so the repository adds controlled gettext wiring and version-pinned source patches.

Space Bar v39 lacks a usable upstream localization path for the audited release. The repository applies an exact-version controlled localization patch covering 109 translated source patterns across preferences, custom-style dialogs, keyboard-shortcut dialogs, and the runtime panel menu.

Bluetooth Battery Meter uses a minimal **16-entry** completion overlay for the BudsLink Companion preferences page. The desired-state restore lock is now v49; the localization installer and verifier retain compatibility with the previously audited v46 build while requiring the audited gettext domain and exact BudsLink source messages. The v49 installation passed its dedicated verifier and gettext smoke test, and the completed preferences page was visually confirmed in Polish after terminating the resident Extension Manager and GNOME Extensions processes that had cached the previous catalog.

Vitals v85 uses a version-pinned completion overlay over its incomplete upstream Polish catalog. ddterm v73 now uses a full 18-entry completion for all audited fuzzy/untranslated catalog gaps plus the localized metadata description for its About window; the dedicated v73 installer/verifier passed on the physical workstation on 2026-09-24.

Advanced Media Controller v31 / 6.5 ships no Polish catalog in the tested archive. The repository carries a complete **276-entry** Polish gettext catalog generated against the exact v31 string template. Its installer/verifier checks version 31, version name 6.5, gettext domain, audited file fingerprints, translation completeness, byte-for-byte installed `.mo` equality, and a runtime gettext smoke test requiring `General` to resolve to `Ogólne`. The preferences UI was visually confirmed in Polish on the physical workstation.

Papers 49.8 uses a minimal completion overlay for the Nautilus document-properties provider, the `No Annotations` status page, and the empty start page. The completed catalog was installed and matched the repository-managed overlay, and all three affected UI areas were visually confirmed in Polish.

Plymouth offline-update localization is now fully physically validated. During a real Fedora offline-update cycle on **2026-09-22**, the physical workstation displayed the update screen in Polish, including `Instalowanie aktualizacji…`, `Nie należy wyłączać komputera`, and translated progress text (`Ukończono 13%` was observed). This closes the previous evidence gap between technically verified initramfs contents and actual user-visible runtime behavior.

`scripts/install-localizations.sh` now manages 29 localization targets/operations: three generic gettext targets, 18 specialized GNOME-extension stages, six application/system stages (Papers, Plymouth, Ptyxis, Extension Manager, Helium, and GNOME Tweaks), one RPM application-menu localization stage, and one selective extension display-name stage. DING v99 is built and verified separately as a managed-system extension. Dedicated localization verifiers are integrated into the main `scripts/verify.sh`. GSConnect v73, ddterm v73, and the complete Ptyxis 50.1 localization passed their dedicated physical checks and visual acceptance, and the final 2026-09-24 full physical verifier completed cleanly at `PASS=256 WARN=0 FAIL=0 SKIP=0`, `VERIFY_RC=0`.

## GSConnect/ddterm v73 localization promotion — 2026-09-24

The physical workstation had independently updated GSConnect and ddterm to v73, creating controlled localization/version drift from the accepted v72 repository state. A read-only audit pinned the exact v73 upstream state before remediation. GSConnect v73 retains 11 prior untranslated messages and adds `Target Device Name`, for a 12-entry completion; its pristine metadata still omits the Shell gettext domain. ddterm v73 contains 10 fuzzy and 8 untranslated Polish catalog entries, so the prior one-entry fix was expanded to a complete 18-entry overlay while retaining the localized metadata description.

The first staged v73 installers completed successfully on the physical Fedora 44 / GNOME 50.5 workstation and both dedicated verifiers passed. The resulting ddterm tree hash remains valid, but the GSConnect hash below was later superseded when the post-login visual audit exposed two source strings missing from the upstream translation catalogs:

```text
GSConnect v73  29bd02e3021fea0146311a623c3cd937dd96b224c41aeb83449d530f3468bffa  (final RunCommand-remediated tree)
ddterm v73     dbd72752dcc7687ab7a14a36ff1780f65e0b75e71245b8fa473e833b229c0d26
```

The audit branch promotes the v73 inventory rows, exact EGO archive SHA-256 pins, and final post-localization tree locks for both ddterm and GSConnect. GSConnect v73 RunCommand names and editor were visually confirmed in Polish after logout/login, with the actual command lines unchanged. The final full physical verifier then completed at `PASS=256 WARN=0 FAIL=0 SKIP=0`, `VERIFY_RC=0`, establishing the 2026-09-24 accepted baseline.

## Important reproducibility decisions

- Dhruva is the canonical dock.
- GNOME `favorite-apps` is audit-only; restore does not force icon order.
- Dhruva dock order and application-folder state are restored separately from GNOME favorites.
- Extension restore is version-aware and reinstalls pinned archives on drift.
- Restore does not run the final verifier in the same GNOME session; a logout/login or reboot is required first.
- Firewalld policy follows the active/default-route network interface instead of blindly assuming the global default zone.
- Android-side Tailscale/KDE Connect split-tunneling is documented but not managed by Fedora automation.
- Third-party extensions remain authored and licensed by their upstream projects; this repository owns only the integration, configuration, localization overlays, validation, and documentation it adds.

## End-of-day stability closure — 2026-09-19

The 2026-09-19 Recovery and Stability Gates were completed without unresolved warnings or failures. Recovery pipeline review found that Background Logo, Browser Switcher, and Dhruva installers existed but were not connected to the main localization pipeline; all three were added to the localization pipeline. At that checkpoint, the pipeline contained 11 version-specific localization installers. Repository consistency passed with 26 enabled extensions and 26 inventory rows. The final physical-host verifier completed with `PASS=226 WARN=0 FAIL=0 SKIP=0`. GNOME Keyring i18n verification completed with `PASS=7 WARN=0 FAIL=0`. Final `git diff --check` was clean and the repository was synchronized with `origin/main`.

## Physical baseline refresh — 2026-09-20

System-level Polish localization was extended and made reproducible for Papers 49.8 / Nautilus document properties, Papers annotations and empty start page, Plymouth offline updates, and Ptyxis 50.1. Papers received a minimal completion overlay, Plymouth's existing Polish catalog and locale data were persisted into initramfs through dracut, and Ptyxis initially received a minimal main gettext-domain bridge that activated libadwaita's existing Polish About-dialog translations. A later physical UI audit found the primary Ptyxis menu still falling back to English, so the repository catalog was expanded to cover the audited main-window/menu messages. The expanded catalog was installed, the dedicated verifier passed, and the restarted Ptyxis menu was visually confirmed in Polish on the physical workstation.

The physical workstation was running GNOME Shell 50.5 during the final acceptance run. After the final Ptyxis and Bluetooth Battery Meter v49 updates, the complete live verifier finished with `PASS=228 WARN=0 FAIL=0 SKIP=0`, `VERIFY_RC=0`, establishing the accepted 2026-09-20 physical baseline at that checkpoint. The historical clean-room VM result remains `PASS=147 WARN=0 FAIL=0 SKIP=8` on Fedora 44 / GNOME 50.4.

## Bluetooth Battery Meter BudsLink localization — 2026-09-20

The active physical installation reports Bluetooth Battery Meter **v49**, and the reproducible extension lock and inventory have now been promoted to v49. Commit `9812dd7` updated the localization tooling to support both builds without silently accepting other versions. The repository overlay completes all **16** untranslated BudsLink Companion messages and preserves a separate pre-completion catalog backup for each supported version.

The physical v49 installer and dedicated verifier completed successfully:

```text
Completion entries: 16
PASS: Bluetooth Battery Meter v49 BudsLink Polish localization matches repository completion
PASS: Bluetooth Battery Meter v49 BudsLink Polish completion installed
```

A direct gettext smoke test resolved `Enable BudsLink integration` to `Włącz integrację z BudsLink`. The initially unchanged UI was traced to resident Extension Manager and GNOME Extensions application-service processes caching the old catalog. After those processes were terminated and the preferences were reopened, the BudsLink page was visually confirmed in Polish.

The localization implementation and runtime result are accepted. The exact EGO v49 archive was validated as UUID `Bluetooth-Battery-Meter@maniacx.github.com`, runtime version 49, and pinned with SHA-256 `53efe7719a55376ba7fdcaf5a837ec3567804489d39446f26bec881e85dd5afc`. The inventory and restore lock now match the physical v49 state.

## GNOME Weather private custom location — 2026-09-20

GNOME Weather 50.0 did not expose one reviewed private location reliably through its normal search, so the project gained a reproducible custom-location mechanism without keeping the real place name or coordinates in public Git.

The public repository contains only `gnome/weather-locations.example.tsv`. Real location data belongs in the gitignored `gnome/weather-locations.local.tsv` and must be restored separately from a private backup.

Physical testing exposed two useful failure modes before promotion: an incorrect coordinate-unit conversion produced implausible temperatures, and a later correction could coexist with an older same-name entry. Both issues were fixed. The manager normalizes reviewed entries by name, installs one detached libgweather location using decimal-degree coordinates, and verifies geographical equivalence through the public libgweather API instead of comparing private serialized bytes.

The integration is part of normal restore and verification when the local private file is present:

```text
install.sh
  -> scripts/restore-gnome.sh
  -> scripts/install-weather-locations.sh
  -> scripts/manage-weather-locations.py --config gnome/weather-locations.local.tsv --apply

scripts/verify.sh
  -> scripts/manage-weather-locations.py --config gnome/weather-locations.local.tsv --verify
```

`gnome-weather` and `python3-gobject` are explicit RPM desired-state dependencies. Repository consistency validation checks the anonymized public example, while the real location remains outside Git. At the GNOME Weather integration checkpoint, the full physical-host verifier completed successfully with `PASS=231 WARN=0 FAIL=0 SKIP=0`, `VERIFY_RC=0` while the private location file was present. The current project-wide accepted aggregate is documented separately below.

## Extension supply-chain hardening — 2026-09-20

H3 and L2 have been implemented and locally validated.

All 21 current extensions.gnome.org user-extension archives are recorded in `gnome/extensions-lock.tsv` with SHA-256 pins. The restore path verifies the digest before extraction and strictly parses `metadata.json`, rejecting checksum mismatch, malformed or duplicate-key JSON, UUID mismatch, runtime-version mismatch, and missing GNOME Shell 50 compatibility.

Dhruva remains pinned to exact upstream commit:

```text
f8121f68fcef48c0324e8cd87fd30bf9a2131962
```

Its GitHub metadata path now uses strict JSON validation and deterministic metadata preparation instead of grep/sed/regex parsing.

Real-source local validation completed with:

```text
REAL_EGO_PASS=21
REAL_EGO_FAIL=0
REAL DHRUVA SOURCE: PASS
```

Negative fixture suites also passed for invalid SHA-256, UUID mismatch, malformed JSON, duplicate JSON keys, runtime-version mismatch, invalid version type, and missing GNOME Shell compatibility.

Current status:

```text
H3: CLOSED
L2: CLOSED
```

Implementation commit `9299954b0b902943df2520d03bf40a87874c7f00` passed GitHub Actions Static checks run #132. Documentation closure commit `85328d0f5c5614c4f9c28f880d79165b85fc3108` passed run #133.

## 2026-09-21 localization and disaster-recovery closure

The physical localization work was closed with a fresh full verifier run from the canonical checkout:

```text
PASS=236 WARN=0 FAIL=0 SKIP=0
VERIFY_RC=0
```

The final GNOME Tweaks 49.0 terminology override was visually confirmed as `Hinting` → `Dopasowanie do pikseli`. VSCodium remains intentionally deferred and is not claimed as reproducibly localized.

A new private offline disaster-recovery generation dated **2026-09-21** was then created after the clean verifier result. It contains compressed read-only Btrfs streams for root, home, and the separate `/var/lib/machines` subvolume, plus `/boot`, EFI, and reconstruction metadata. Zstandard integrity tests passed, and the final 21-entry `SHA256SUMS` manifest was verified with `SHA256_VERIFY_RC=0`. The private artifacts and machine identifiers remain outside Git.

## D-H1 trusted firewalld boundary — CLOSED

P0.1 / D-H1 is **implemented, repository-tested, and physically accepted** on the Fedora 44 / GNOME 50.5 workstation.

Implemented and accepted controls:

- physical restore requires an explicitly reviewed `TRUSTED_WIFI_UUID` before setup stages begin;
- the active/default-route connection must be Wi-Fi and its NetworkManager UUID must match the reviewed UUID;
- optional `TRUSTED_WIFI_PROFILE` can additionally pin the profile name;
- an untrusted UUID is rejected before NetworkManager/firewalld mutation;
- `workstation-kdeconnect` converges to exact state with only `dhcpv6-client`, `mdns`, and `kdeconnect`;
- `ssh`, forwarding, masquerade, explicit ports/protocols/sources, forward/source ports, ICMP blocks, ICMP inversion, and rich rules are absent from the trusted zone;
- `kdeconnect` is removed from every other permanent firewalld zone, including the default fallback zone, without changing unrelated fallback-zone services or ports;
- previous profile/zone state is captured and rollback is exercised by repository fixtures;
- virtualized clean-room environments without a trusted physical Wi-Fi profile receive an explicit environment `SKIP`.

Repository fixtures passed for untrusted-profile zero-mutation rejection, dirty-zone exact-state convergence, cross-zone KDE Connect isolation, unrelated fallback-state preservation, and rollback restoration.

Physical acceptance evidence on 2026-09-21:

```text
saved Wi-Fi zone: workstation-kdeconnect
active interface zone: workstation-kdeconnect
runtime services: dhcpv6-client kdeconnect mdns
permanent services: dhcpv6-client kdeconnect mdns
forward: no
masquerade: no
ports/protocols/sources/rich rules: none
FedoraWorkstation: kdeconnect absent
Internet reachability: PASS (1.1.1.1 and cloudflare.com, 0% packet loss)
```

The default `FedoraWorkstation` fallback zone remains otherwise unchanged in this closure; its broader generic defaults are outside the trusted Wi-Fi exact-state policy and will be evaluated under the next explicit network/security verification work rather than changed implicitly.

## D-H2 + D-H3 security verification — CLOSED

P0.2 / D-H2 and D-H3 are **implemented, repository-tested, and physically accepted** on the Fedora 44 / GNOME 50.5 workstation.

D-H2 added explicit live verification for:

- SELinux `Enforcing` state and current-boot AVC denial detection;
- `sshd.service` and `sshd.socket` disabled/inactive state plus absence of a TCP/22 listener;
- kernel lockdown in `integrity` or stronger mode;
- NVIDIA module signature metadata and enrolled-MOK signer identity;
- trusted Wi-Fi `workstation-kdeconnect` runtime/permanent exact state, including target, services, forwarding, masquerade, ICMP inversion, explicit ports/protocols/sources, forward/source ports, ICMP blocks, rich rules, and cross-zone KDE Connect exposure.

D-H3 made required desired-state acceptance fail-closed:

- missing required RPMs now fail;
- missing required external repositories, including the VPCS COPR, now fail;
- missing/inactive Tailscale now fails;
- the Flatpak manifest and Flathub remote are verified explicitly and missing required applications fail;
- required Wi-Fi/security desired state fails instead of degrading to advisory warnings;
- the final verifier returns success only when both `FAIL=0` and `WARN=0`.

Repository fixtures cover valid physical posture and negative cases for SELinux permissive mode, current-boot AVC denials, active SSH, trusted-zone service drift, cross-zone KDE Connect exposure, unenrolled NVIDIA signer identity, runtime firewalld target handling, and systems where the akmods certificate file is not directly readable/present while the loaded module signer is verifiably enrolled.

Physical acceptance result on 2026-09-21:

```text
PASS=246 WARN=0 FAIL=0 SKIP=0
VERIFY_RC=0
```

D-H2 status: **CLOSED / PHYSICALLY ACCEPTED**.

D-H3 status: **CLOSED / PHYSICALLY ACCEPTED**.

## D-H4 GNOME extension tree integrity — CLOSED

P0.3 / D-H4 is **implemented, repository-tested, and physically accepted** on the Fedora 44 / GNOME 50.5 workstation.

Implemented controls:

- `gnome/extensions-tree-lock.tsv` records the accepted deterministic SHA-256 for all 22 enabled user-extension trees;
- hashing covers relative paths, entry type, regular-file contents, regular-file modes, and symlink targets while intentionally excluding volatile mtime/UID/GID metadata;
- the repository validator requires complete, unique, version-matched, syntactically valid tree-lock entries for every enabled user extension;
- the full `scripts/verify.sh` performs fail-closed whole-tree comparison against the accepted lock;
- `scripts/install-extensions.sh` no longer treats a matching runtime version as sufficient: same-version tree drift is detected and triggers restoration from the existing pinned source lock;
- repository fixtures prove detection of changed file contents, added files, regular-file mode changes, symlink-target changes, and same-version tampering;
- integration-contract fixtures ensure future refactoring cannot silently detach tree integrity from restore or final verification.

Physical acceptance evidence on 2026-09-21:

```text
22/22 enabled user-extension trees: PASS
TREE_RC=0

controlled tamper test:
TAMPER_RC=3

tree restored to accepted SHA-256:
RESTORED_RC=0

full physical verifier:
PASS=247 WARN=0 FAIL=0 SKIP=0
VERIFY_RC=0
```

The controlled tamper test used a temporary inert file in `user-theme@gnome-shell-extensions.gcampax.github.com`; the integrity verifier rejected the modified tree despite the runtime version remaining `79`, then accepted the tree again after the file was removed.

D-H4 status: **CLOSED / PHYSICALLY ACCEPTED**.

With D-H4 closed, all four High-severity findings from the 2026-09-21 audit remediation track are closed.
## DING System Monitor desktop-menu integration — PHYSICALLY ACCEPTED

The DING v97 desktop background context menu contains the repository-managed `Monitor systemu` entry directly below `Otwórz w terminalu`. The 2026-09-25 visual consistency pass also completed the remaining desktop-menu and `Sortuj według...` submenu labels in Polish, including `Nowy folder`, `Wklej`, `Zaznacz wszystko`, `Rozmieść ikony`, `Wyświetl pulpit w menedżerze plików`, `Zmień tło…`, `Ustawienia ikon pulpitu`, and the name/type/date/size sorting choices.

Implementation and acceptance details:

- `patches/gnome-extensions/ding/desktopMenu-system-monitor.patch` adds the menu action and a gettext-managed `System Monitor` entry;
- `scripts/install-ding-system-monitor-menu.sh` applies the patch fail-closed only to the audited DING v97 runtime;
- `scripts/verify-ding-system-monitor-menu.sh` verifies the exact action block, gettext-managed menu entry, Polish `Monitor systemu` runtime label, runtime version, and GNOME System Monitor desktop file;
- `install.sh` restores the customization as part of the normal workstation rebuild;
- `scripts/verify.sh` includes the customization in final physical acceptance;
- `gnome-system-monitor` is an explicit RPM dependency;
- `gnome/extensions-tree-lock.tsv` was updated only after visual confirmation and dedicated verification, so D-H4 continues to protect the customized final DING tree.

Initial System Monitor integration acceptance was completed on 2026-09-21. After the 2026-09-25 full menu-translation pass, the final accepted DING v97 tree is:

```text
DING menu visual/function test: PASS
DING tree hash: f1ec256c26a42371ab80cd331a82efafe42766c1d5608a953fad14fa8512ca73
PASS=256 WARN=0 FAIL=0 SKIP=0
```

Status: **PHYSICALLY ACCEPTED / REPRODUCIBLE**.

## Application cleanup — PHYSICALLY ACCEPTED

A controlled workstation cleanup removed applications that were no longer part of the intended workflow:

- GNOME Snapshot (`snapshot`) was removed; it was not part of the repository RPM manifest;
- GNOME Boxes (`gnome-boxes`) was removed because VirtualBox remains the project virtualization platform;
- Fedora Media Writer (`mediawriter`) was removed;
- `htop` was removed while `btop` and GNOME System Monitor remain available.

Removing GNOME Boxes also allowed DNF to remove its now-unused libvirt/GlusterFS support dependencies. The repository RPM manifest was updated to remove only the three packages that had previously been explicit desired-state entries: `gnome-boxes`, `mediawriter`, and `htop`.

Final physical verification after cleanup:

```text
PASS=246 WARN=0 FAIL=0 SKIP=0
VERIFY_RC=0
```

Status: **PHYSICALLY ACCEPTED / DESIRED STATE UPDATED**.

## Repository validation

Repository-only validation is automated through `scripts/check-static.sh`, which is used both locally and by GitHub Actions. It covers Bash syntax, error-level ShellCheck findings, Python syntax, gettext catalogs, JSON validation, desired-state inventory consistency, and current-tree high-confidence secret scanning.

GitHub Actions also runs a dedicated history-aware secret gate from a complete, non-shallow checkout. `scripts/scan-secrets.py --history` enumerates every reachable historical Git blob, checks secret-like historical filenames, and scans textual blob contents without printing matched secret values. A repository fixture proves that a synthetic token committed and later removed from the current tree is still detected by the history scan.

The live-system verifier is:

```bash
bash scripts/verify.sh
```

`FAIL` means required state is not satisfied. `WARN` means an actionable mismatch requires review. `SKIP` is used only for documented environment-specific exclusions.

## Current confidence

The repository has passed a clean-room functional restore test for Fedora 44 / GNOME 50.4 and a zero-warning, zero-failure physical-host verification on the Fedora 44 / GNOME 50.5 workstation after the accepted security, networking, extension, system-localization, GNOME Weather, localization, D-H4 integrity, DING menu, application-cleanup, User Themes and selective extension-display-name changes. The last Fedora 44/GNOME physical-host aggregate, refreshed on 2026-10-01, was `PASS=277 WARN=0 FAIL=0 SKIP=0`, `VERIFY_RC=0`. The accepted repository-trust layer verifies reviewed source URLs, local OpenPGP trust-anchor material, full fingerprints, package-signature enforcement, expected package signer identity, and COPR package scoping. ArcMenu v74, GSConnect v73, DING v99, Helium 0.18.1.1, GNOME Tweaks 49.0, and the remaining managed localization targets are physically accepted; the GNOME Tweaks `Hinting` override is visually confirmed, Bluetooth Battery Meter v49 is source-pinned with its validated EGO archive, and the private Weather location remains part of the verified local desired state without publishing its identifying data.

This does not make the repository a full disk backup. Personal files, credentials, SSH private keys, Wi-Fi secrets, browser profiles, password-manager data, Tailscale node identity, private signing keys, and other private state must be restored separately.

## 2026-09-24 Tailscale firewalld isolation — IMPLEMENTED / PHYSICALLY ACCEPTED

Issue #11 identified a concrete gap in the broader firewalld fallback path.

Observed before remediation:

```text
tailscale0 -> no explicit firewalld zone
default fallback -> FedoraWorkstation
FedoraWorkstation -> TCP/22 + TCP/UDP 1025-65535 allowed
remote Tailnet scan:
22/tcp      closed
1716/tcp    open
27036/tcp   open
```

The local listeners behind the two confirmed open ports were GSConnect/KDE Connect on TCP/1716 and Steam on TCP/27036.

A bounded runtime A/B test moved `tailscale0` into a rejecting zone without changing the trusted Wi-Fi policy. Fedora retained outbound Tailscale connectivity to the Windows peer, while the same remote scan changed all three tested ports to `filtered`.

The accepted design is now a dedicated exact-state zone:

```text
zone: workstation-tailscale
interface: tailscale0
target: DROP
services: none
ports: none
protocols: none
sources: none
forward: no
masquerade: no
rich rules: none
```

The configuration survived `firewall-cmd --reload` and a physical reboot. After reboot, `tailscale0` remained in `workstation-tailscale`, the trusted Wi-Fi interface remained in `workstation-kdeconnect`, outbound `tailscale ping` still passed, and TCP/22, TCP/1716 and TCP/27036 remained `filtered` from the Windows Tailnet peer.

Repository work makes this state reproducible through `network/tailscale-firewall-zone.sh`, installer integration, static fixtures and explicit security-posture verification. After correcting the portable runtime target check, the dedicated physical security verifier completed at `PASS=62 WARN=0 FAIL=0 SKIP=0`, and the complete workstation verifier completed at `PASS=256 WARN=0 FAIL=0 SKIP=0`, `VERIFY_RC=0`. The `workstation-tailscale` policy is therefore part of the accepted 2026-09-24 physical baseline.

## Engineering roadmap

The canonical forward-looking plan is maintained in [ROADMAP.md](ROADMAP.md).
This status document remains the source of truth for the currently accepted
physical baseline; roadmap entries remain planned work until their own
acceptance criteria and required validation gates pass.

## Planned desktop-environment expansion

Public Issue #12 now tracks a future **GNOME + KDE Plasma** coexistence design. This is an outstanding reproducibility feature; the Fedora 44 / GNOME 50.5 restore acceptance is now historical and has **not** been superseded by a Fedora 45/KDE clean-room run.

The intended first phase keeps GNOME as the canonical production desktop and adds KDE Plasma as an optional alternate session without replacing GNOME or changing the display manager at the same time. Promotion into the supported desired state requires explicit validation of session switching and rollback, XDG portals, MIME/default applications, keyring/KWallet behavior, autostart interactions, Wayland behavior, networking/Tailscale, audio, Bluetooth, removable storage, reproducible KDE configuration capture/restore, and the full repository verifier.

## Remaining work

The High-severity audit-remediation track is complete. Remaining work is medium/lower-risk hardening, planned desktop-environment work, and routine lifecycle maintenance:
- complete the planned GNOME + KDE Plasma coexistence validation tracked by Issue #12 before treating KDE as part of the supported desired state;
- introduce LUKS during a future controlled reinstall/restore if full-disk encryption is desired; in-place conversion remains intentionally deferred;
- keep package and GNOME extension pins current as Fedora evolves;
- repeat the clean-room restore test after material restore-path or supported-baseline changes;
- keep private machine-specific configuration and signing material separate from the public repository;
- rerun physical-host verification after material desired-state changes, especially kernel/NVIDIA updates;
- re-audit version-pinned localization whenever an extension or application version changes;
- keep VSCodium localization explicitly deferred until it is intentionally brought into scope;
- follow `docs/UPGRADE.md` for future Fedora/GNOME major-version changes, including target-release repository review, clean-room validation, physical acceptance, and post-upgrade DR refresh.

The separate disaster-recovery layer is documented in `docs/DISASTER-RECOVERY.md`; the detailed total-failure operational sequence is documented in `docs/DISASTER-RECOVERY-RUNBOOK.md`. These complement rather than replace the repository-based rebuild path.

## Acceptance criteria

The tested baseline is considered accepted when required packages, repositories, GNOME extensions, schemas, curated GNOME state, localization artifacts, required services, selected security controls, Secure Boot/NVIDIA signing state, and network/firewalld policy all match the documented desired state, while private data remains outside the public repository.

`scripts/verify.sh` must report zero `WARN` and zero `FAIL` on the validated physical target.

**Last complete accepted physical aggregate: `PASS=277 WARN=0 FAIL=0 SKIP=0`, `VERIFY_RC=0`.**
