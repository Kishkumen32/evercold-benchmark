# FFXIV Evercold Linux standalone benchmark — sanitized publication dataset

This directory contains the release-ready, sanitized data prepared from ten retained standalone
Evercold captures on one physical desktop. The original benchmark harness was removed after the
campaign closed; every number here is derived from the retained evidence archive, not from a new
run. No synthetic benchmark data is generated or shipped.

## Files

| Path | Purpose |
|---|---|
| [`data/manifest.json`](data/manifest.json) | Included runs, sanitized configuration labels, file pointers, cohort, exclusions, provenance checks |
| [`data/summaries.json`](data/summaries.json) | Typed per-run, per-window statistics, row/exclusion checks, statuses; renderer-reported score/FPS/load-time values omitted |
| [`data/summary.schema.json`](data/summary.schema.json) | JSON Schema for `summaries.json` |
| [`data/headline.json`](data/headline.json) | The four headline rows, independently recomputed and matched exactly |
| [`data/recurrence.json`](data/recurrence.json) | Elapsed-only designated-point anchors, major clusters, 0.5 s bins, family grouping, sensitivity variants |
| [`data/settings.json`](data/settings.json) | Verified sanitized common environment, graphics arguments, limiter, DXVK and variant settings; paths and raw device identities omitted |
| [`data/runs/<run-id>.csv`](data/runs) | Lossless telemetry-only full-stream rows: `elapsed_ns,frametime_ms` (raw numeric literals, kept rows in order) — the single canonical raw-frame representation (no duplicate per-run JSON copy) |

### Run IDs and dispositions

All ten records are `cohort: audio-enabled-v1`, direct-renderer, same sealed payload and renderer,
and the same 41 ordered `SYS.*` graphics arguments. Renderer-reported provisional score, average
FPS and load-time values were verified privately for consistency but are **not published**
(omitted from every release artifact, including JSON, schema, downloads and derived metadata).
Frame-time statistics here are derived solely from the MangoHud logger frame times: `mean_fps` is
`1000 * n / sum(frametime_ms)`, qualitatively distinct from any renderer-reported average FPS.

| Run ID | Label | Configuration | Exit | Status in this dataset |
|---|---|---|---|---:|
| `a2-cold` | A2 Cold | XWayland · DXVK 3.1.1 · MangoHud late 120 | 0 | clean |
| `a2-warm` | A2 Warm | XWayland · DXVK 3.1.1 · MangoHud late 120 | 0 | clean |
| `c2-cold` | C2 Cold | Native Wayland · DXVK 3.1.1 · MangoHud late 120 | 0 | clean |
| `c2-warm` | C2 Warm | Native Wayland · DXVK 3.1.1 · MangoHud late 120 | 0 | clean |
| `c3-cold` | C3 Cold | Native Wayland · DXVK 3.1.1 · DXVK 120 | 0 | clean |
| `c3-warm-exit-1` | C3 Warm (exit 1) | Native Wayland · DXVK 3.1.1 · DXVK 120 | **1** | **unclean, qualified**; retained telemetry included; no cache snapshot published |
| `d2-cold` | D2 Cold | Native Wayland · DXVK 3.2.1 · MangoHud late 120 | 0 | clean |
| `d2-warm` | D2 Warm | Native Wayland · DXVK 3.2.1 · MangoHud late 120 | 0 | clean |
| `d3-cold-retry` | D3 Cold (retry) | Native Wayland · DXVK 3.2.1 · DXVK 120 | 0 | clean retry |
| `d3-warm` | D3 Warm | Native Wayland · DXVK 3.2.1 · DXVK 120 | 0 | clean |

Every label and record for `c3-warm-exit-1` carries the exit 1 tag (`exit_code: 1`,
`qualified: true`, label `C3 Warm (exit 1)`). The original D3 Cold attempt (exit 137) is
**excluded from every statistic, aggregate, mask and ranking** and is not present in this
dataset; `d3-cold-retry` is the clean D3 Cold capture and the one D3 Warm seeded from.

Not included in this ten-record cohort: C1 Cold (exit 137, invalid), C1 Warm (never completed),
legacy A2 attempts, and the older and silent A2 reference captures.

## Verified headline rows

Whole retained stream, kept rows after the one-row logger-startup exclusion; mean fps is
`1000 * n / sum(frametime_ms)`, 1% low is `1000 / mean(worst ceil(0.01*n) frame times)`, 0.1% low
is `1000 / mean(worst ceil(0.001*n) frame times)`, and `>100 ms` is the strict count. These four
rows were recomputed from the retained CSVs and match the project brief exactly.

| Configuration | Mean FPS | 1% low FPS | 0.1% low FPS | >100 ms |
|---|---:|---:|---:|---:|
| C2 Cold | 105.44 | 35.00 | 9.65 | 16 |
| C2 Warm | 106.79 | 43.44 | 16.16 | 2 |
| D2 Cold | 105.98 | 36.29 | 9.81 | 14 |
| D2 Warm | 107.04 | 43.88 | 16.61 | 2 |

## Selection and retention checks

For each included record, the private staging pipeline selected the telemetry CSV only from
`retained/manifest.json` (`assessment.renderer_csv.selected_file == bound_file`, confidence
`positive-scoped-writable-fd`), not by filename. Configuration evidence and the renderer-reported
score/average-FPS/load-time fields were likewise selected and verified privately for consistency;
no raw report (INI, logs or capture metadata) and none of those renderer-reported values is
published. For every selected CSV, byte count and SHA-256 were re-verified against the same
relative path in `retained_files`. Each observation recorded one positive CSV bind
(`csv_bind_limit_exceeded: false`, `multiple_exact_renderers_observed: false`). All selected
manifests are `retention_phase: archive durable` with `evidence_retained: true`. The retained
archive was verified at SHA-256
`81af0e8c3f7974b07cafc6519ffec57fdd758267ca6e3701c7bad332cb642004`.

Cache receipts were checked where published: `sha256(cache-commit.json) ==
cache-ready.receipt_sha256` and `sha256(retained/manifest.json) ==
cache-commit.telemetry_manifest_sha256` hold for every record that published a snapshot
(all records except `c3-warm-exit-1`). Snapshot manifest payloads are absent from the archive,
so the commit-to-snapshot-manifest hash and `compatibility_sha256` linkage could not be
re-verified from this archive alone. Every Warm `cache-access.json` says
`status: "warm reuse unverified"`, `overflow_or_watch_loss: true`, and
`original_snapshot_unchanged: true`; no cache hit rate or compile-time saving is claimed.

## Frame stream, units and exclusion rule

The raw logger schema is `mangohud-0.8.4-per-frame`. Only `elapsed` and `frametime` are published.
`elapsed_ns` is integer nanoseconds on the MangoHud logger clock (relative; logging starts before
the first scene). `frametime_ms` is milliseconds. Per-run CSV files preserve the exact raw numeric
literals for these two fields and are the single canonical raw-frame representation (no duplicate
JSON copy). Non-telemetry columns, raw logs, screenshots, renderer-reported values and private
metadata are not published.

Exclusion rule, applied identically to all ten records:

> Drop a row iff `frametime <= 0 ms` **or** `frametime_ms > 100 * coincident_clock_interval_ms`,
> where the coincident interval is the row's own `elapsed` nanoseconds for row 0 and the increment
> over the immediately preceding numeric row otherwise.

Exactly one logger-startup row is dropped per record (10 rows total across the ten records).
No row was dropped for being slow, inconvenient, or outside a scene. The retained-row
`fps * frametime` agreement holds within `0.0055`; the reconstruction residual of kept frame
time plus the dropped clock interval against the end of the logger clock is within `0.05 s`
(observed `-0.009` to `-0.005 s`), consistent with the logger-start offset. Kept rows remain
in their original order; full capture windows include startup, loading, transitions and the end
phase.

## Windows, statistics and rate denominator

Windows are split on logger elapsed time only:

- `full_stream`: all kept rows.
- `w0_30`: `0 <= elapsed_ns < 30e9` (startup/cache/compile region; not a score).
- `w30_180`: `30e9 <= elapsed_ns < 180e9`.
- `w180`: `elapsed_ns >= 180e9`.

Every window publishes:

- `frames`, `duration_s`, `rate_denominator_s`, `logger_span_s`.
- `mean_fps = 1000 * n / sum(frametime_ms)` in exact rational arithmetic over the float frame
  times (never a mean of the `fps` column and never a benchmark score).
- Nearest-rank percentiles `p1`, `p10`, `p25`, `p50`, `p75`, `p90`, `p95`, `p99`, `p99.9`
  in ms, `k = ceil(p*n)`, no interpolation.
- Reciprocal lows `low1_fps` and `low01_fps` as `1000 / mean(worst k frame times)` for
  `k = ceil(0.01*n)` and `ceil(0.001*n)`.
- Population `sd_ms` and `var_ms2` in exact rational arithmetic.
- Strict counts `gt_8_33`, `gt_16_67`, `gt_33_33`, `gt_50`, `gt_100` for frame times strictly
  greater than the literal thresholds `8.33`, `16.67`, `33.33`, `50`, `100` ms.
- `rates_per_min` for each threshold. **Precise denominator:** for every window and threshold,
  `rate_per_min = count * 60 / duration_s`, where `duration_s` is the sum of that window's
  included `frametime_ms` divided by 1000 (the kept frame-time duration), not logger elapsed
  span and not wall time. `rate_denominator_s` is published alongside.
- Plateau summary: target `1000/120 = 8.3333... ms`, median reciprocal label `1000/p50_ms`
  (a label only, never a rate, cap or throughput), fractions within `+/-0.05 ms` and
  `+/-0.02 ms`, literal fractions `<= 7.917 ms` and `>= 8.750 ms`, plus
  `lt_5pct_fast_pct` for frames strictly below `1000/120 * 0.95 = 7.9167 ms` (the
  historical table's "≤7.917 ms" column matches this 5%-fast boundary; the literal
  `<= 7.917` value is published separately and differs by at most 0.03 percentage points in
  7 of 24 historical plateau cells).

`data/headline.json` and `data/summary.schema.json` describe the exact typed shape.

## Recurrence method and bins

- **Anchors**: six renderer-written designated-point image filenames carry private write times;
  anchors are published only as elapsed seconds rebased on the selected logger-start second,
  giving about +/-1 s resolution. No wall-clock time is published. These are coarse sequence
  markers, not present timestamps and not a scene anchor (`scene_anchor.status` is unavailable in
  all ten records).
- **Clusters**: frames `> 16.67 ms` split at an inter-frame gap `> 0.5 s` on logger elapsed;
  cluster start/end are the first/last long-frame elapsed time and peak is the maximum frame time
  in the cluster. A **major cluster** has peak `>= 25 ms`.
- **Documented family grouping** (`documented_eight_record_cohort`): the C2/C3/D2/D3 eight
  primary records (the historical cohort) pool their `>= 180 s` major-cluster starts; single-link
  at `3.0 s` against the family's current maximum end; retain a family only if all eight records
  contribute. A retained family is excluded from variant B as one shared window
  `[min start - 0.5 s, max end + 1.0 s]` unless its midpoint is within `3.0 s` of one of the six
  median designated write times (skip test). This reproduces four families
  (`205.69-211.99`, `263.41-266.08`, `296.04-298.00`, `372.79-397.69` s); the skip test retains
  two exclusion windows (`262.91-267.08`, `372.29-398.69` s). The alternative reading that
  excludes all four family windows is also reported as a sensitivity.
- **Nested variants** for `>= 180 s`: `raw_w180`; `A_minus_anchor` (exclude each record's own
  anchor windows `[t_i - 1.0, t_i + 2.0]` s, inclusive); `D_minus_anchor_tail` (A plus exclude
  rows at or after that record's own P6 anchor time); `B_minus_anchor_families_tail` (D plus the
  shared family exclusion windows). No rule was tuned per arm.
- **Seven-clean sensitivity** drops `c3-warm-exit-1` from the documented eight-record cohort and
  reports raw `>= 180 s` and proxy B ranges. **Extended ten-record cohort** adds the A2 pair and
  reports a nine-clean sensitivity (also dropping `c3-warm-exit-1`), labelled separately.
- **Bins** (`bins_0_5s_full_stream` per run): columns `[bin_start_s, frames, gt_8_33, gt_16_67,
  gt_33_33, gt_50, gt_100, max_frametime_ms]` on 0.5 s bins aligned at 0.0 s over the full stream.
  `max_frametime_ms` is the exact bin maximum so significant spikes are preserved; full-resolution
  values are in the per-run CSV. Empty bins are zero-filled.

Recurrence is descriptive on the logger's relative clock only. The logger starts at logging, the
designated markers move by up to a few seconds between runs, and no per-frame scene marker exists:
these are relative-clock recurrences and coarse sequence anchors, not a matched scene or matched
interval.

## Settings and cross-session qualification

`data/settings.json` records the verified common and per-run settings without private paths or raw
device identities (sandbox path-valued environment variables, display-socket paths, audio device
identifiers and PCI/render-node identifiers are omitted):

- CPU `AMD Ryzen 7 7800X3D 8-Core Processor`, GPU `NVIDIA GeForce RTX 4070 Ti SUPER`, driver strings
  as logged (`NVIDIA 615.78.8` in DXVK logs; `615.78.08` in the NVML manifest).
- The same 41 ordered `SYS.*` arguments in all ten records (Maximum-preset controls, borderless
  `ScreenMode=2`, `3440x1440`, `SYS.Fps=0`), delivered by argv; `FFXIV.cfg` retains installer
  defaults only (not effective settings).
- MangoHud `fps_limit_method=late`, `fps_limit=120` for the MangoHud arms and `fps_limit=0` for
  the DXVK-120 arms; `log_interval=0`, `log_duration=0`, `autostart_log=1`, `no_display=0`,
  `fps_sampling_period=500`; the PCI device selector is omitted.
- DXVK effective config: `d3d11.cachedDynamicResources = vi` in all; `dxvk.maxFrameRate = -1`
  (C2/A2/D2) or `120` (C3/D3); DXVK 3.2.1 also logs `dxvk.enablePresentTiming = False` (D2/D3).
- Logged creation-time present mode is `VK_PRESENT_MODE_IMMEDIATE_KHR (dynamic: yes)` in every
  record; per-present mode, any FIFO/vsync interval, VRR policy, compositor pacing and actual
  scanout are unverified. The DXGI adapter reported to the app is masked (adapter IDs omitted);
  the render device is the RTX 4070 Ti SUPER.
- NTsync: renderer NTsync FD observed; `server_ntsync_fd` is null in all ten (not established on
  the wineserver side).
- **Cross-session difference**: the A2 Cold/Warm pair ran in an earlier session on kernel
  `7.3.8-arch1-1`, libvulkan `1.4.363` and nvidia-egl `1.0.6`; C2/C3/D2/D3 ran in a later session
  on kernel `7.3.9-arch1-1`, libvulkan `1.4.370` and nvidia-egl `1.0.7`. The package set differs
  between sessions. A2-versus-C2/D2 contrasts therefore bundle WSI with a kernel/Vulkan userspace
  update, in addition to Cold/Warm, DXVK and limiter differences.

## Interpretation limits

- Descriptive, single-pass, exploratory; one attempt per cell and mode. No matched scene, no A/A
  control, no repetition protocol, no confidence interval and no inferential or causal claim.
- Cold-to-Warm differences are early-window effects; in `>= 180 s` raw means, the tail is dominated
  by the recurring end region. The declared steady proxy converges the arms; residuals remain the
  non-recurring remainder.
- Hitch counts and means are nearly decoupled; `1000/p50` is only a reciprocal label.
- Cache seeding is demonstrated for Warm records; reuse is not established
  (`warm reuse unverified`), and no hit rate, compile saving or per-layer attribution is claimed.
- Renderer-reported provisional score, average FPS and load-time values are not published; they
  were verified privately only for consistency. Frame-time-derived `mean_fps` is not the
  renderer-reported average FPS, and no renderer-reported loading or score value is a frame
  statistic. This dataset implies no production or Phase 2 recommendation.
- GPU NVML sidecar, CPU/GPU telemetry columns, screenshot thumbnails, cache snapshot payloads and
  raw renderer reports (INI/log files) were not part of this narrow release extraction; claims
  resting only on those remain historical-only.

## License, attribution and disclaimer

- **Original sanitized measurements only:** the per-run frame-time streams and the statistics
  derived from them in this dataset are original sanitized measurements by **Kish**, released
  under the Creative Commons Attribution 4.0 International license (CC BY 4.0),
  <https://creativecommons.org/licenses/by/4.0/>. Reuse must credit Kish and indicate if changes
  were made.
- **Third-party material excluded:** this license and attribution cover only those original
  sanitized measurements. It does not cover or grant rights in any third-party material,
  including FINAL FANTASY XIV names, benchmark assets or screenshots; MangoHud; DXVK; Wine; GPU,
  driver or hardware vendor names or marks; or any retained raw report. All such third-party
  material remains subject to its own terms and is not redistributed here.
- **Unofficial:** this is an unofficial, independent, fan-made benchmark dataset. It is not
  affiliated with, sponsored by, or endorsed by Square Enix Co., Ltd., FINAL FANTASY XIV, the
  FINAL FANTASY XIV benchmark, or the authors of MangoHud, DXVK, Wine or any GPU driver.
