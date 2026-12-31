# 2026-11-28 — Brave Origin efficiency lab (B.01–B.05e.1)

**Decision: PASS_WITH_REVIEW; keep operator-accepted local configuration.** Physical-host evidence supplied by the operator (terminal outputs, screenshots and browser media/GPU exports); not independently replayed, not CI, not a clean-room restore. This is a within-Brave optimization study, not a matched comparison against Helium or another browser. No change to browser defaults, installer, package manifests, accepted restore baseline or repository desired state. Fedora 45/KDE restore remains HOLD.

## Environment and changes

Fedora 45, kernel 7.3.4-300.fc45.x86_64, KDE Wayland, SELinux Enforcing. Lenovo Legion 5 / Ryzen 7 5800H (16 logical CPUs), AMD Cezanne iGPU (radeonsi; Mesa reports renoir), RTX 3060 Laptop (NVIDIA 620.70.06), 16 GB installed RAM / 13,808 MiB usable in the memory benchmark. External 2560x1440 display; HDR not tested. Brave Origin RPM 1.100.58-1.x86_64, Chromium 158.0.8127.42, Mesa 26.2.7, libva 2.24.0. Active production graphics adapter AMD, native Wayland, ANGLE OpenGL, GaneshGL; render node D128 as observed. NVIDIA was queried, not stress-tested; no per-process NVIDIA power/utilization attribution.

- B.01–B.03: read-only baseline, GPU/codec, PSS and sandbox diagnostics. Historical initial PSS 2368.4 MiB (24 processes); later renderer PSS fell without forced restart. No controlled evidence of a leak or its absence over long periods.
- B.04a: operator installed only `mesa-va-drivers-freeworld-26.2.7-1.fc45.x86_64` from RPM Fusion (DNF transaction #207). No manual library replacement. Stock Mesa remains installed; all observed Mesa DRI/GL/EGL/Vulkan x86_64/i686 versions remain aligned at 26.2.7. No i686 Freeworld install was required for this test.
- B.04b: restarted Brave with permission; H.264 720p30 VA-API playback verified in media-internals. Production GPU report exposes eight decode profiles after restart versus two before.
- B.04c: operator confirmed hardware acceleration retained, background apps after closing disabled, Memory Saver enabled, exceptions for critical work/study sites configured. Existing session restoration retained. No new experimental/security-disabling production flags added. Temporary test profiles were used for A/B runs; no production profile used for these runs.

## Memory and interactive stability

B.05a manual proactive discard of inactive non-critical tabs: median PSS 2104.0 → 1978.0 MiB (126.0 MiB / 5.99% lower), three samples each, complete coverage (21/21 before, 20/20 after); renderer count 13 → 12, system available memory 7793 → 7934 MiB, swap 777 → 776 MiB; PSI totals unchanged. This measures manual discard, not automatic Memory Saver timing; historical B.01 is not a matched baseline.

B.05d: nine samples over 120 s, 22 processes / 14 renderers throughout, PSS coverage 22/22 each. PSS initial 2360.0, final 2239.2, median 2317.0, peak 2360.0 MiB; delta -120.8 MiB. Minimum available RAM 5218.4 MiB, swap unchanged at 1131.7 MiB. Memory PSI displayed 0.00% throughout, cumulative some/full increased 763/745 microseconds. Operator reported smooth ChatGPT use. PASS for bounded observation, not proof against a long-run leak, future logout or every web-app issue.

## Multimedia results

CPU percentages are aggregate browser-tree user+system CPU time normalized to one logical CPU, not total host utilization or power. Synthetic 30 s local video clips; 4K refers to encoded material, scaled for display, not native 4K/HDR presentation. 4K runs used independent temporary profiles, identical clip within each A/B pair, default acceleration vs `--disable-accelerated-video-decode` only in SOFTWARE. Five seconds warm-up and three approximately five-second synchronized CPU/frame windows, visible/playing checks, stable process counts in all completed 4K measurements. FPS is estimated from non-dropped video frames over the measurement window, not physical display refresh.

| Codec / input | Mode | CPU median % | Measured frames / dropped | FPS | Decoder evidence |
| --- | --- | ---: | --- | ---: | --- |
| H.264 High 1080p60, 7.20 Mb/s | HW | 39.50 | 9304 / 30 (cumulative) | NOT_RUN | VaapiVideoDecoder, platform=true |
| H.264 High 1080p60 | SW | 70.81 | NOT_RUN | NOT_RUN | FFmpegVideoDecoder, platform=false |
| H.264 High 4K60, 25.21 Mb/s | HW | 24.80 | 901 / 0 | 59.96 | VaapiVideoDecoder, platform=true |
| H.264 High 4K60 | SW | 260.44 | 902 / 0 | 60.00 | FFmpegVideoDecoder, platform=false |
| HEVC Main 4K60, 35.91 Mb/s | HW | 23.61 | 901 / 0 | 59.96 | VaapiVideoDecoder, platform=true |
| HEVC Main 4K60 | SW | NOT_RUN | NOT_RUN | NOT_RUN | NotSupportedError in this build/configuration |
| HEVC Main10 4K60, 36.20 Mb/s | HW | 23.00 | 902 / 0 | 60.02 | VaapiVideoDecoder, platform=true |
| HEVC Main10 4K60 | SW | NOT_RUN | NOT_RUN | NOT_RUN | Not tested |
| VP9 Profile 0 4K60, 71.96 Mb/s | HW | 26.20 | 901 / 0 | 59.96 | VaapiVideoDecoder, platform=true, confirmed in repeated run |
| VP9 Profile 0 4K60 | SW | 478.16 | 905 / 8 | 59.56 | VpxVideoDecoder, platform=false |

4K CPU samples (HW/SW): H.264 25.87/24.80/23.40 and 260.44/261.98/259.22; HEVC Main HW 27.64/23.61/22.40; Main10 HW 26.26/23.00/22.60; VP9 25.86/26.20/27.60 and 462.96/478.16/552.83. Measurement intervals approximately 15.03 s; zero waiting events. Four HW scenario counters sum to 3605 frames / zero dropped, not a single continuous run. VP9 HW decoder export has a different localhost port from the measured run; confirms same scenario in a subsequent run, not simultaneous decoder telemetry for the earlier CPU samples.

CPU reduction relative to SW: H.264 4K60 90.48% (10.50x less CPU time per unit wall time), VP9 4K60 94.52% (18.25x); H.264 1080p60 44.22% preliminary (samples 39.50/47.29/31.53 vs 23.53/107.73/70.81, HW process churn, SW variation, cumulative HW frame counts and missing SW frame counts). No direct 1080p vs 4K performance ranking: methodology changed. VP9 support existed before Freeworld; its A/B benefit is not an installation gain. HEVC software failure establishes only that this playback path failed with acceleration disabled, not that CPU decoding is impossible in other applications. Main10 test is SDR BT.709, not HDR.

### Reproduction boundaries

Use identical synthetic files and separate temporary profiles; do not log into them. FFmpeg generation must use `-nostdin` and stdin redirection when embedded in shell heredocs. The initial script failed due to FFmpeg consuming shell input; initial SOFTWARE launch also failed (GTK/GLib messages, root cause unproven); retry with fresh profile and blank startup succeeded. 4K HTTP server bound to 127.0.0.1 only; no Range support, connection resets logged in both H.264 runs without observed interruption in measured window. Measure browser process tree via /proc/PID/stat identity (PID + start time), synchronized getVideoPlaybackQuality deltas and wall/media time. Export media-internals before closing test profile. No power/temperature comparison, repeated randomized A/B confidence intervals, streaming service-wide claims, actual HDR or cross-browser acceptance. Brief-lived processes between snapshots can be missed; KWin and server CPU excluded. Synthetic VP9 bitrate unusually high; codec quality/compression not matched. 1080p had transient decoder underflows; recovered. Scripts and raw logs remain local; only sanitized aggregates published.

## B.05e — Final audit and follow-up

Default VA-API loads /usr/lib64/dri-freeworld/radeonsi_drv_video.so. Stock VA-API works with explicit driver path /usr/lib64/dri and driver name radeonsi. Freeworld advertises H.264 baseline/main/high, HEVC Main/Main10, VP9 profiles 0/2, VC-1 and video processing; encoding profiles advertised at driver level do not mean Brave encoding is enabled. MPEG-2 Simple/Main and JPEG Baseline absent in default Freeworld list but still present in stock driver. AV1 not advertised by AMD iGPU. Production brave://gpu: hardware Canvas, compositing, rasterization, video decode, WebGL, WebGPU; video encode software only, main Vulkan backend disabled; eight decode profiles (H.264 baseline/main/high, VP9 0/2, HEVC main/main10/main still-picture). Advertised resolution maxima are not tested throughput. GPU crash count 0 in current browser session; ANGLE shader program link/binary-load warnings remain, no causal regression established.

Security: renderer Seccomp=2, filters=1, NNP=1 for all 14 observed renderers. brave://sandbox reports namespace, PID/network namespaces, Seccomp-BPF and TSYNC active; Yama broker/non-broker no. kernel.yama.ptrace_scope=0. Production GPU process reports Sandboxed=false, Seccomp=0, filters=0, NNP=1, same observed user/PID/mount/network namespaces as shell. Warning InitializeSandbox() called with multiple threads. This was observed before Freeworld as well; absence of causal evidence is not proof of safety. No checked sandbox-disabling flags found; that does not certify all isolation. GPU sandbox, Yama policy and ANGLE warnings remain OPEN REVIEW; do not force unsafe flags or change security policy as part of this lab. Final NVIDIA query succeeded, not a full GPU regression test.

## B.05e.1 — Rollback preflight PASS, not executed

Stock driver symlink and resolved /usr/lib64/libgallium-26.2.7.so owned by mesa-dri-drivers-26.2.7-1.fc45.x86_64 (also provides mesa-va-drivers; absence of separate RPM is expected here). Freeworld symlink and resolved /usr/lib64/dri-freeworld/libgallium-26.2.7.so owned by mesa-va-drivers-freeworld. Both driver paths initialized successfully. No replacement of stock package.

Recheck transaction before any actual rollback:

```bash
sudo dnf --cacheonly --assumeno remove --no-autoremove mesa-va-drivers-freeworld.x86_64
```

Observed simulation: one removal only, 53 MiB freed, no install, canceled as expected. If explicitly authorized and proposed removals still match, close Brave safely, then run `sudo dnf remove --no-autoremove mesa-va-drivers-freeworld.x86_64`. Reopen browser, recheck package ownership and default VA-API, GPU report and playback. Do not execute now. For per-application stock VA-API diagnosis without package change:

```bash
LIBVA_DRIVERS_PATH=/usr/lib64/dri LIBVA_DRIVER_NAME=radeonsi vainfo --display drm --device /dev/dri/renderD128
```

Verify device identity after upgrades; recheck Freeworld/Mesa version compatibility, codec availability, sandbox, playback and transaction plan after Mesa/Brave/Fedora updates. Revert Memory Saver/background settings manually only if needed, preserving user sessions and original settings; no destructive profile reset. Rollback execution and post-rollback runtime remain NOT_RUN.

**Final:** technical phase complete; user acceptance PASS for current observed usability; retain local configuration. Security follow-ups open; no default-browser migration, no automated install, no restore promotion.
