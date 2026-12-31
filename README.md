# Fedora Workstation Setup

**2026-12-20 — latest recorded file-manager checkpoint (documentation only):** OpenXplorer Fedora R5 (`openxplorer-native-2.1.6-1.r5.fc45.x86_64`) is the reported local installation and remains in maintenance. Cargo check, packaging and bounded visual/startup acceptance were recorded. Full regression was waived for this checkpoint; R5 file operations and rollback remain NOT_TESTED, source-to-package provenance HOLD. This is not a new verification or general deployment. Fedora 44/GNOME 50.5 remains the last accepted reproducible restore; Fedora 45/KDE restore and deployment HOLD. R4.2 and R3 records below remain historical. Upstream 2.1.10 has not been confirmed installed locally.

## Historical status — 2026-12-13 (documentation-only refresh)

| Area | Status |
| --- | --- |
| Physical workstation | Fedora 45 / KDE Wayland; earlier hardware and software snapshots are historical |
| Last accepted reproducible restore | Fedora 44 / GNOME 50.5; Fedora 45/KDE clean-room restore HOLD |
| File manager | OpenXplorer Fedora R4.2 locally installed; December 7 R3 default-handler and Meta+E migration passed 5/5 bounded checks, **not requalified for R4.2** |
| OpenXplorer | R4.2 local RPM installation confirmed; context-menu acceptance PASS in bounded scope; MAINTENANCE. R3 migration CLOSED and historical 160/160 LAB PASS remain dated evidence |
| Remaining qualification | R4.2 rollback, Meta+E and pinned icon not separately confirmed. Historical R3 limitations (shared KDE bus, full R3.06, r2 rollback and device/theme checks) remain NOT_TESTED in their scope |
| Graphite Finder | Project discontinued; removed in a separately approved local cleanup, postcheck PASS |
| Graphite Desktop | Deferred by operator; historical November 30 Qt pilot SIGSEGV unresolved in available evidence; no system-wide integration promoted |
| Installer | [Draft #70](https://github.com/wojko6/fedora-workstation-setup/pull/70), HEAD `a27cc90e`, [static CI PASS](https://github.com/wojko6/fedora-workstation-setup/actions/runs/45781514263), not mergeable at review; no installed capability or physical restore proof |

Local operator acceptance is not a general deployment or installer promotion.
DEPLOYMENT_GATE=HOLD outside this workstation; Fedora 45/KDE restore remains HOLD.
Start with [PROJECT-STATUS](PROJECT-STATUS.md), [December 7 worklog](docs/WORKLOG-2026-12-07.md), [November 30 historical worklog](docs/WORKLOG-2026-11-30.md), [recovery documentation](docs/DISASTER-RECOVERY.md) and [security policy](SECURITY.md). Earlier dated Finder and laboratory checkpoints below are historical.

> **2026-11-26 source-state reconciliation (historical snapshot; see the latest checkpoint above; not a runtime test):** installer preflight/check-mode [issue #31](https://github.com/wojko6/fedora-workstation-setup/issues/31) remains open. [PR #70](https://github.com/wojko6/fedora-workstation-setup/pull/70) is OPEN/DRAFT, HEAD `3340d9fd664bc747463ffbc3cfa7cd85fbf3d9a1`; [Static checks run 45628171780](https://github.com/wojko6/fedora-workstation-setup/actions/runs/45628171780) completed successfully on that exact HEAD. The candidate is not on `main`; review, Fedora 44/GNOME clean-room replay and physical acceptance remain pending. The candidate instructions below apply only to the PR source branch until source integration, not to the existing installed `main` capability. Source integration alone does not establish restore acceptance. Historical Fedora 44/GNOME 50.5 restore evidence is unchanged; Fedora 45/KDE restore and deployment remain HOLD.

Reproducible setup for my Fedora workstation.

The goal of this repository is to rebuild the workstation after a clean Fedora installation without restoring an old system image. It documents and automates packages, GNOME configuration, extensions, desktop launchers, networking fixes, selected security hardening, and repository-managed localization.

## 2026-11-27 — Graphite Desktop and ABI maintenance (bounded local checkpoint)

The operator restored ShapeCorners against KWin 6.8.3 without restarting the compositor, accepted Finder's rounded corners and hidden local menu, and deployed local ABI Guard 0.3.0-dev3 plus an active 30-minute user timer. 35/35 internal/laboratory tests passed; production apply remains NOOP-only, real alert delivery and post-login activation are pending. [Technical worklog](docs/WORKLOG-2026-11-27.md). Fedora 45/KDE clean-room restore remains HOLD; this is not a repository-managed installer.

## 2026-11-16 — bounded Finder default and Krema integration

The operator confirmed local Finder KDE LAB v1.9 Polish runtime, four functional test groups, GIO directory default handling (`finder-kde-lab-v19.desktop`), and a correctly grouped Krema dock pin (`org.brhett.finder.desktop`). Stock Dolphin remains installed; the operator separately confirmed `Meta+E` opens Finder, and a bounded portal app-ID registration retest passed (desktop entry valid, registry call succeeded, no portal warning in the captured launch log). Post-relogin/portal workflow testing and Fedora 45/KDE clean-room restore remain open. [Deployment and rollback details](docs/finder-kde-lab-deployment-2026-11-16.md) · [Krema Polish localization deployment](docs/krema-polish-localization-2026-11-16.md). The Fedora 45/KDE reproducible baseline is still HOLD.

## Source-documentation checkpoint — 2026-11-15

The physical workstation state below was **reported and boundedly checked on
2026-11-10**, not newly measured today. Subsequent Finder Graphite experiments
and the pending dialog-origin audit are documented in the [Nov 13](docs/WORKLOG-2026-11-13.md)
and [Nov 14](docs/WORKLOG-2026-11-14.md) worklogs, published in
[PR #59](https://github.com/wojko6/fedora-workstation-setup/pull/59).
The [Nov 12 OpenNOW record](docs/WORKLOG-2026-11-12.md) is app-only.
Source publication does not approve a system Dolphin replacement or establish
a complete Fedora 45/KDE restore. The accepted **historical** reproducible
baseline remains Fedora 44/GNOME 50.5. See the
[documentation reconciliation](docs/audits/2026-11-15-documentation-consistency.md).

## Current physical workstation — 2026-11-10

- **Running OS:** Fedora **45**, kernel **7.3.3-300.fc45.x86_64**
- **Session:** KDE Plasma **6.8.2**, Wayland
- **GPU:** NVIDIA RTX 3060 Laptop GPU, **620.70.06 Open Kernel Module** (working external DisplayPort output)
- **Hardware:** Lenovo Legion 5 15ACH6H; Realtek RTL8852AE Wi-Fi
- **Post-upgrade:** physical boot, telemetry ingestion, VirtualBox UEFI start and one S3 suspend/resume cycle passed with a single NVIDIA memory-allocation warning; see [the 2026-11-10 worklog](docs/WORKLOG-2026-11-10.md).
- **Not yet validated:** clean-room Fedora 45 restore, complete Fedora 45/KDE desired-state verification, full VirtualBox guest OS boot, repeated GPU sleep cycles, or bare-metal recovery.

## Last fully validated reproducible restore baseline (historical)

- Fedora 44
- GNOME 50.5
- Wayland
- Lenovo Legion 5 15ACH6H
- Wi-Fi: Realtek RTL8852AE (`rtw89_8852ae`)

> **2026-10-10 desktop pilot:** KDE Plasma 6.7.5 / Wayland is now running
> successfully on the physical Fedora 44 workstation. This is an operational
> smoke-test checkpoint, **not** a new reproducible desired-state baseline.
> **GNOME fallback/switching failed** during the same day's session test.
> KDE was recovered on TTY3; post-recovery checks showed zero failed
> system/user units and successful recent ASUS infrastructure jobs. This
> does **not** resolve the switching lifecycle defect. Brave normal-mode
> connectivity remains a separate deferred issue.
> GNOME/GDM remain installed; KDE full coexistence and restore gates are
> still open under [Issue #12](https://github.com/wojko6/fedora-workstation-setup/issues/12).
> See the [2026-10-10 worklog](docs/WORKLOG-2026-10-10.md) for the incident,
> recovery evidence, open issues, and USB keyboard follow-up.

> **2026-10-11 NVIDIA / suspend update:** the current physical KDE Wayland
> session uses the signed NVIDIA **610.57.04 Open** driver after a verified
> rollback from 615.71.09. Two controlled `deep` suspend/resume cycles
> restored the GPU and desktop, but **both** triggered a repeatable
> `kscreenlocker_greet` SIGSEGV in PlasmaQuick 6.7.5. The workaround is
> only a **partial mitigation**, not KDE power-management acceptance.
> Preserve the operator's closed-lid external DP-2 2560×1440@180 Hz setup;
> upstream [KDE Bug #526934](https://bugs.kde.org/show_bug.cgi?id=526934)
> and local [Issue #51](https://github.com/wojko6/fedora-workstation-setup/issues/51)
> remain open. See [2026-10-11 worklog](docs/WORKLOG-2026-10-11.md).
> GNOME 50.5 remains the accepted reproducible baseline.

> **2026-10-13 NVIDIA recovery update:** a DNF5 update reinstalled NVIDIA
> **615.71.09** and kernel **7.2.9-201** while no NVIDIA version lock was
> configured; a new display/suspend recovery failure followed. The operator
> restored the 12 verified NVIDIA **610.57.04** RPMs, removed only the
> conflicting 615 kmod, selected the retained kernel **7.2.9-200** and
> added **10 exact-version DNF5 locks**. After reboot, KDE Wayland and one
> screen-off/on plus one `deep` sleep/resume test succeeded; journal confirmed
> `PM: suspend exit`. DNF5 `installonly_limit=5` now keeps more fallback
> kernels (not a permanent pin). **Both kernel and driver changed**, so
> attribution remains open; prior KDE `kscreenlocker_greet` crashes remain
> unresolved under [Issue #51](https://github.com/wojko6/fedora-workstation-setup/issues/51)
> and [KDE Bug #526934](https://bugs.kde.org/show_bug.cgi?id=526934).
> See [2026-10-13 worklog](docs/WORKLOG-2026-10-13.md) and
> [incident report](docs/incidents/2026-10-13-nvidia-615-resume-regression.md).
> GNOME 50.5 remains the accepted reproducible baseline.

> **2026-11-04 operator checkpoint (not a promoted baseline):** the physical Fedora 44 session was reported as **KDE Plasma 6.8.2 / Wayland**, with NVIDIA **610.57.04** and ten exact-version DNF5 locks retained. A later `mokutil --sb-state` read reported **SecureBoot disabled** (earlier readings differed; no cause or time of change proven). Recent NVIDIA `/var/tmp` VRAM-state remediation restored the external display after a reported resume check, but **full regression, clean-room acceptance and promotion of KDE are not certified**. The [Fedora 45/NVIDIA 620 preflight](docs/upgrade-preflights/2026-11-04-fedora45-nvidia620.md) covers package checks B1–B8 only; full B9 was **not run** and installation remains **HOLD**. The dated October KDE/NVIDIA evidence above is historical, not a claim that Plasma is still 6.7.5.

> **2026-11-07 optional KDE UI localization (B291/B292):** Polish Mac Tahoe Liquid Global Menu (54 messages) and Launcher (45 messages) were installed and visually checked on the active KDE session. The four verified `.po`/`.mo` files and a user-only, opt-in restore script are archived in [`localization/kde-tahoe/`](localization/kde-tahoe/README.md). This is not a KDE clean-room acceptance or a change of the accepted GNOME baseline.

> **2026-11-07 update-maintenance checkpoint (no package changes):** the operator's read-only Fedora 44 / Plasma 6.8.2 audit found ten NVIDIA 610.57.04 versionlocks and **no enabled Fedora 45 test repository** in the current host listing. A nine-package DNF5 `--assumeno` trial, with one new `python3-filelock` dependency and no removals, was **not executed**. Four Flatpak updates were listed; none installed. KWin/Mesa/NVIDIA/kernel changes and Fedora 45 remain **HOLD**. See [the 2026-11-07 closeout](docs/WORKLOG-2026-11-07.md). The accepted reproducible GNOME baseline is unchanged.

> **Optional software evaluation list (2026-11-07):** a single
> [test watchlist](docs/TEST-WATCHLIST.md) now tracks candidate desktop tools,
> Android/Fedora integrations, local AI improvements and homelab experiments.
> It records priorities, safe trial boundaries and existing project issues.
> Being listed does **not** authorize installation, enable network access,
> grant permissions or change the accepted desktop baseline.

## Engineering roadmap

The last fully accepted **repository-managed reproducible restore baseline** remains **Fedora 44 / GNOME Shell 50.5 / Wayland**. This is distinct from the physically running Fedora 45 / KDE Wayland session recorded on 2026-11-10.

The canonical technical roadmap is maintained in [ROADMAP.md](ROADMAP.md).
It separates near-term hardening, recurring lifecycle maintenance, major
validation milestones and later/conditional work while keeping planned changes
distinct from the accepted desired state.

[Issue #17](https://github.com/wojko6/fedora-workstation-setup/issues/17) remains
the umbrella execution tracker, and the public GitHub Project tracks workflow
state. Individual issues retain their detailed acceptance criteria.

## Validation status

The historical Fedora 44 / GNOME 50.4 baseline was validated with a clean-room restore in an Oracle VirtualBox VM. The current physical workstation has since advanced to GNOME Shell 50.5.

Clean-room result:

```text
PASS=147 WARN=0 FAIL=0 SKIP=8
```

After the 2026-10-01 lifecycle acceptance, the physical workstation completed the current accepted run with:

```text
PASS=277 WARN=0 FAIL=0 SKIP=0
VERIFY_RC=0
```

This is the last complete accepted historical physical-host aggregate for the Fedora 44 / GNOME 50.5 desired state; it has not been re-run as a Fedora 45/KDE acceptance. It includes the accepted localization state, explicit live security-posture verification, fail-closed required-state enforcement, deterministic whole-tree integrity verification for 21 enabled per-user GNOME extensions, ArcMenu v74 / 70.0 with the audited gettext-domain binding fix, GSConnect v73, and DING v99 migrated to a root-owned managed-system tree under `/usr/local/share/gnome-shell/extensions/`. The DING v99 build is source-archive SHA-256 pinned, permission-normalized before hashing, carries the repository Polish menu plus `Monitor systemu` integration, rejects stale per-user/pending-update copies, and is accepted at managed-tree SHA-256 `08a0c6e4ecb72c8e4693134c061cedfc88090054c98179de3dfd2fac2669a714`. A private GNOME Weather custom location remains part of the validated physical desired state, while its identifying name and coordinates are intentionally excluded from the public repository.

External RPM repository trust is also fail-closed: RPM Fusion, Brave, Helium COPR, and VPCS COPR are checked against reviewed source locations, local trust-anchor material, full OpenPGP fingerprints, package-signature verification, expected package signers, and COPR package scopes. Repository changes are guarded by a static validation workflow. The same `scripts/check-static.sh` entrypoint is used locally and in GitHub Actions to validate Bash syntax, error-level ShellCheck findings, Python syntax, gettext catalogs, JSON files, and desired-state inventory consistency.

The 2026-09-17 extension compatibility refresh accepted ArcMenu, Bluetooth Battery Meter, Caffeine, GSConnect, Tiling Shell, and User Themes into the continuing desired state. Freon also passed compatibility testing at that time but was later deliberately removed. Media Controls was removed because the installed release did not declare GNOME 50 compatibility, while Dash2Dock Animated was removed because Dhruva is the canonical dock and running both produced duplicate docks. Advanced Media Controller v31 / 6.5 was subsequently added after physical-host testing. See [`docs/gnome-extension-audit-2026-09-17.md`](docs/gnome-extension-audit-2026-09-17.md).

GSConnect was validated beyond shell-extension state: its user D-Bus service was registered and responsive, and the `kdeconnect` firewalld service was confirmed in the dedicated active Wi-Fi `workstation-kdeconnect` zone. Phone-side Tailscale split-tunneling policy is intentionally outside Fedora desired state.

The workstation also defines a dedicated `workstation-tailscale` firewalld zone for `tailscale0`. Its base policy is `target=DROP` with no firewalld services, broad explicit ports, protocols, sources, forwarding, masquerade, or ICMP inversion. When the private ASUS Edge syslog-ng collector configuration is present, the exact state contains one narrowly derived rich-rule exception: the single Tailscale `/32` source declared by the collector may reach its TCP collector port (6514 by default). No private Tailnet address is stored in the public repository. This prevents unrelated Tailscale traffic from falling through to Fedora's broader `FedoraWorkstation` default-zone policy while preserving outbound/established Tailscale connectivity and the explicit logging path. A live 2026-09-24 A/B test changed remote TCP/1716 and TCP/27036 from `open` to `filtered`, the dedicated-zone assignment persisted across reboot, and the final physical verifier accepted both runtime and permanent Tailscale-zone state.

The physical validation also includes reproducible LLMNR disablement, kernel pointer hardening, disabled GNOME/GVfs WS-Discovery, the physically accepted D-H1 trusted-Wi-Fi firewalld boundary, the D-H2/D-H3 fail-closed verifier layer, D-H4 whole-tree GNOME-extension integrity, and the version-pinned DING v99 managed-system deployment that launches GNOME System Monitor. The active Wi-Fi profile is gated by reviewed NetworkManager UUID and uses the dedicated `workstation-kdeconnect` zone in exact state with only `dhcpv6-client`, `mdns`, and `kdeconnect`; SSH, forwarding, masquerade, explicit ports/protocols/sources and rich rules are absent, while `kdeconnect` is removed from every other permanent zone. The verifier also checks SELinux/AVC state, disabled SSH service/socket and TCP/22 listener state, kernel lockdown, NVIDIA/MOK signing evidence, runtime/permanent firewalld exact state, required RPM/repository/Tailscale/Flatpak state, 21 enabled per-user extension trees against `gnome/extensions-tree-lock.tsv` plus the managed-system DING tree against `gnome/managed-system-extensions.tsv`; the physical target is accepted only with zero FAIL and zero WARN. A historical smoke test after the NVIDIA 615.71.09 update also confirmed an active Secure Boot path and signed module, plus reproducible DDC/CI support for external-monitor brightness control. This does not describe the current runtime driver, which was subsequently rolled back to 610.57.04 on 2026-10-11. LUKS remains explicitly deferred; the repository does not claim full-disk encryption for the current installation.

NordVPN, gNordVPN-Local, and Freon are intentionally absent from the current workstation desired state. Tailscale remains the supported overlay/VPN component tracked by the repository.

## Polish localization

The desired state includes reproducible Polish localization support for selected GNOME Shell extensions. The Dhruva integration maintains a 393-message gettext catalog, a 20-patch source localization set, and generated Polish CLDR metadata for all 1907 emoji used by the tested extension source. GSConnect v73 uses a 22-entry managed catalog plus gettext-domain and factory RunCommand-name fixes; Tiling Shell v76 / 17.3 uses a 17-entry completion plus gettext-managed editor legend labels. Caffeine v60 uses a 5-entry completion for audited preferences gaps.

The repository also manages localization for Just Perfection v37, Spotlight v15 / 2026.15, Space Bar v39, Vitals v85, ddterm v73, Advanced Media Controller v31 / 6.5, Papers 49.8 / Nautilus document properties, Plymouth offline updates, and Ptyxis 50.1. Space Bar uses an exact-version controlled source localization because its audited release has no usable gettext path. Advanced Media Controller uses a complete 276-entry Polish gettext catalog pinned to the exact v31 / 6.5 build and verified with a runtime gettext smoke test. Vitals and ddterm use completion strategies over demonstrated upstream gaps; ddterm v73 carries an 18-entry completion plus localized metadata description. Papers uses a minimal merged gettext overlay, Plymouth persists Fedora's existing Polish catalog and locale data into initramfs, and Ptyxis uses a version-pinned main-domain completion covering the audited main window/menu, terminal context menu, search, inspector, title dialog, and search options while also activating libadwaita's Polish About-dialog strings. Those initially audited in-application Ptyxis areas were visually confirmed in Polish on 2026-09-24. A subsequent complete preferences scan found 189 unresolved resource occurrences representing 152 unique msgids across six preference/profile/shortcut resources, and a separate GNOME Shell launcher gap (`New Window`, `New Tab`, `Preferences`) was traced to missing Polish `Name[pl]` entries in the package-owned desktop file. PR #24, squash-merged to `main` as `4141507`, added 162 unique translations from the current audit cycle, exact runtime-resource coverage across eight embedded UI resources, separate gettext checks for the C-generated `Add Link`, `Add Profile`, `Show Fewer Palettes`, and `Select Font` labels, and an exact-build/fingerprint-pinned launcher remediation. The expanded Ptyxis state was installed on the physical Fedora 44 workstation, visually confirmed in Polish, and accepted by the full verifier at `PASS=256 WARN=0 FAIL=0 SKIP=0`, `VERIFY_RC=0`. On 2026-09-22, a real physical offline-update cycle visually confirmed the Plymouth screen in Polish, including `Instalowanie aktualizacji…`, `Nie należy wyłączać komputera`, and the translated progress text.

`scripts/install-localizations.sh` manages 29 localization targets/operations: three generic gettext targets, 18 specialized GNOME-extension stages, six application/system stages (Papers, Plymouth, Ptyxis, Extension Manager, Helium, and GNOME Tweaks), one RPM application-menu localization stage, and one selective extension display-name stage. DING v99 is intentionally outside that generic pipeline because its customized runtime is built and installed as one fingerprint-pinned managed-system tree. Their dedicated checks are integrated into the main `scripts/verify.sh`. The 2026-10-01 physical acceptance includes the managed DING v99 Polish desktop menu and `Monitor systemu` action, User Themes v79 / 50.4, the selective Polish extension display-name pass, ArcMenu v74 / 70.0, GSConnect v73, ddterm v73, complete Ptyxis 50.1 localization, Blur my Shell v72, the corrected 64-entry Clipboard Indicator v71 completion, Extension Manager 0.6.5, Helium 0.18.1.1 / Chromium 154.0.8037.57, GNOME Tweaks 49.0, and the remaining managed localization targets in the clean `PASS=277 WARN=0 FAIL=0 SKIP=0` full verifier. The GNOME Tweaks `Hinting` terminology override is physically confirmed as `Dopasowanie do pikseli`. VSCodium 1.135.06055 remains intentionally deferred and is not claimed as reproducibly localized. Details are tracked in [`docs/LOCALIZATION-STATUS.md`](docs/LOCALIZATION-STATUS.md).

Dhruva's dock state is also reproducible. The repository stores a sanitized desired dock order and application-folder definition in `gnome/dhruva/dock-state.json`; `scripts/install-dhruva-config.sh` restores that state after the GNOME configuration stage, and `scripts/verify.sh` detects drift. Machine-specific paths and private local folder state are intentionally excluded.


GNOME Weather custom locations are reproducible without publishing private location data or storing opaque dconf state. The public repository contains only `gnome/weather-locations.example.tsv`; real names and WGS84 coordinates belong in the gitignored `gnome/weather-locations.local.tsv`. `scripts/manage-weather-locations.py` uses libgweather serialization to install and verify exactly one matching private location, and the restore stage runs after the curated GNOME dconf restore so it is not overwritten.

The latest private offline disaster-recovery generation, created on 2026-09-21 after the clean physical verification, passed Zstandard integrity tests and a full 21-entry SHA-256 manifest verification. The private artifacts remain outside Git.

See [`PROJECT-STATUS.md`](PROJECT-STATUS.md) for the current acceptance and security-validation status, [`docs/README.md`](docs/README.md) for the documentation index, [`docs/CLEAN-ROOM-RESTORE-REPORT.md`](docs/CLEAN-ROOM-RESTORE-REPORT.md) for the clean-room validation report, [`docs/gnome-extension-audit-2026-09-17.md`](docs/gnome-extension-audit-2026-09-17.md) for the GNOME extension refresh, [`docs/LOCALIZATION-STATUS.md`](docs/LOCALIZATION-STATUS.md) for Polish localization coverage, and [`docs/DISASTER-RECOVERY.md`](docs/DISASTER-RECOVERY.md) for the offline disaster-recovery strategy. The detailed total-failure operational sequence is documented separately in [`docs/DISASTER-RECOVERY-RUNBOOK.md`](docs/DISASTER-RECOVERY-RUNBOOK.md).

## Third-party components and project scope

GNOME Shell extensions integrated by this repository remain the work of their respective upstream authors and retain their upstream licenses. This project does not claim authorship of those extensions. Its scope is reproducible deployment, version/inventory tracking, configuration, compatibility and runtime validation, selected localization work, conflict handling, security integration, and documentation.

## Design

The repository stores the desired configuration, not private user data. Secrets, Wi-Fi credentials, SSH private keys, browser profiles, password-manager vaults, raw shell history, VPN authentication state, private/precise location data, and other sensitive state must never be committed.

The proposed [Fedora Graphite Design System](docs/design/FEDORA-GRAPHITE-DESIGN-SYSTEM.md) defines a coherent visual and interaction direction for the physical KDE pilot: neutral graphite, restrained steel-blue accents, consistent toolbar/menu/navigation patterns, and accessibility-first cross-toolkit integration. Finder Graphite is an isolated local reference pilot, not a modification of the stock Dolphin. The design is **not** an installed theme, a completed cross-application conversion, or an accepted reproducible KDE restore baseline.

## Restore flow

**Candidate instructions for PR #70 (Fedora 44/GNOME only).** Use an explicitly reviewed checkout containing the candidate preflight code; the current `main` branch is not evidence that these options are available. Do not run these commands to restore Fedora 45/KDE. `--check` validates and prints the plan without executing the restore stages; `--apply` changes the host and requires separate approval.

```bash
git clone https://github.com/wojko6/fedora-workstation-setup.git
cd fedora-workstation-setup
```

Before continuing, select the reviewed PR revision in this checkout and verify that it contains the candidate `install.sh` and `scripts/install-preflight.sh`. Do not pass `--check` to the legacy installer: revisions without this option may execute the restore instead.

```bash
# Review the trusted physical Wi-Fi profile first; do not derive trust
# automatically from whichever network happens to be active.
nmcli -f NAME,UUID,TYPE connection show

export TRUSTED_WIFI_UUID='<reviewed-networkmanager-uuid>'
bash install.sh --check
```

Only after reviewing the plan, resolving any failures and obtaining separate approval to change the host:

```bash
bash install.sh --apply
```

Both commands run the same local preflight; `--apply` runs a fresh preflight before any stage. A mandatory failure blocks all restore stages. Calling `bash install.sh` without arguments runs the checked apply path, not the read-only check. A passing preflight is not a successful restore; an apply-stage failure may leave partial host changes. See the [restore procedure](docs/RESTORE.md#installer-preflight-and-retry) for exit codes, deferred dependencies and retry instructions.

On a physical host, `TRUSTED_WIFI_UUID` is mandatory and is deliberately kept outside Git. The firewalld stage rejects an active Wi-Fi connection whose UUID does not match the reviewed value before changing NetworkManager or firewalld state. `TRUSTED_WIFI_PROFILE` may additionally be supplied to pin the expected human-readable profile name. In a virtualized clean-room environment without a trusted physical Wi-Fi profile, the trusted-Wi-Fi firewall stage is an explicit environment `SKIP`.

The dedicated `workstation-kdeconnect` zone is managed as exact state for the trusted Wi-Fi profile: only `dhcpv6-client`, `mdns`, and `kdeconnect` services are allowed; SSH, forwarding, masquerade, explicit ports/protocols/sources, forward/source ports, ICMP blocks, and rich rules are removed. The stage snapshots its previous zone/profile state and rolls back on configuration failure.

The separate `workstation-tailscale` zone is also managed as exact state. It binds only `tailscale0`, uses a `DROP` target, and exposes no firewalld services or explicit ports. The restore stage can prepare the permanent interface binding even before a private Tailscale node identity is restored; when `tailscale0` exists, runtime assignment is verified as well.

`install.sh` orchestrates the restore stages in `scripts/` and is designed to remain conservative and safe to rerun where practical. The restore also covers the official GeForce NOW user Flatpak and the SHA-256-pinned GNOME/GTK Theme Switcher. The restored desktop policy keeps ASUS SSH when private configuration is available, Steam, Brave Origin, and GeForce NOW; DING supplies Home and Trash virtual icons. It deliberately does **not** run the final verifier in the same GNOME session, because newly installed extensions and Shell metadata may not be fully active until the session is restarted. After `install.sh` completes, sign out and back in (or reboot), then run `bash scripts/verify.sh` from the repository directory.

## Repository layout

- `packages/` — RPM and Flatpak package manifests
- `gnome/` — GNOME and extension configuration
- [`localization/`](localization/README.md) — repository-managed translation sources
- `network/` — reproducible network fixes
- `security/` — selected reproducible workstation hardening
- `desktop/` — user launchers and desktop configuration
- [`patches/`](patches/README.md) — local changes that cannot be expressed as normal settings
- [`scripts/`](scripts/README.md) — installation, audit, and verification stages
- [`docs/`](docs/README.md) — restore, validation, recovery, and maintenance documentation

## Verification

After restore and the required GNOME session restart:

```bash
bash scripts/verify.sh
```

Current accepted physical-workstation result:

```text
PASS=277 WARN=0 FAIL=0 SKIP=0
VERIFY_RC=0
```

The 2026-10-01 acceptance adds the DING v99 managed-system lifecycle design and preserves the previously accepted exact-version localization and security state.

Repository-only validation can be run with:

```bash
bash scripts/check-static.sh
python3 scripts/validate-repository.py
```

The historical clean-room result and environment-specific SKIP interpretation are documented in [`docs/CLEAN-ROOM-RESTORE-REPORT.md`](docs/CLEAN-ROOM-RESTORE-REPORT.md).

## Limitations

This repository is a reproducible rebuild definition, not a full-disk backup. Personal files, credentials, SSH private keys, Wi-Fi secrets, browser profiles, password-manager data, Tailscale node identity, and private signing material remain outside Git.

## Maintenance

Fedora major-version changes follow the controlled lifecycle in [`docs/UPGRADE.md`](docs/UPGRADE.md): target-release repository review, clean-room validation, physical upgrade, full verifier acceptance, and only then baseline promotion.

After material Fedora, GNOME, kernel/NVIDIA, extension, localization, restore, or security-policy changes:

1. run repository static validation;
2. run the full physical-host verifier;
3. repeat clean-room restore testing when the restore path or supported baseline changes;
4. update the documented accepted baseline only after those checks pass.
