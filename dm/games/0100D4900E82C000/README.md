# Metro 2033 Redux (`0100D4900E82C000`)

Base game 1.0.0 (`v0`), NintendoSDK 8.2.0 (`nnSdk`, `NVN`, `libz`), 4A Engine on NVN. Modules `main` (`85c362cc9790f0edf23749b041953c51`) and `sdk` (`3ae34e689d7a35f13cbf42bfd672af8b`); `main.npdm` uses a 39-bit address space with 0 MiB system resource.

## Shaders

- 854 unique shaders (463 pixel, 391 vertex), 913 variation pairs, 0 compute shaders, all stored in `shaders.nx`.
- `shader_files.tsv` lists 1 of 66 RomFS files (`shaders.nx`). Measured on Poco F7 (`v0`): full split **38.38 s** vs targeted split **1.79 s** (byte-for-byte match across all 4 tables).
- All 913/913 shader programs prepared on device; 593 graphics pipelines created during a 20.8-minute run with 0 failures.

## Android test results

Tested on Poco F7 (`Xiaomi 25053PC47I`, Snapdragon 8s Gen 4 / Adreno 825, Android 16 / SDK 36) with `Turnip_Gen8_V39-patched`:

- **Stability & pacing**: 37,500+ frames (~20.8 minutes) from boot through intro, menus, prologue, and station exploration at a steady **30.0-30.1 FPS** (`interval 2 100%`, frame time p50 `33.31 ms` / p95 `33.53 ms`, GPU busy p50 `5.4-6.9 ms` / p90 `8.1-10.2 ms`, 7 dropped frames total, 0 crashes/hangs, clean exit).
- **Memory**: `heap 1.98 GB` of `3.25 GB` heap region; peak footprint **1,312 MiB** (`~1.28 GiB`).
- **Smoke route**: `smoke.tsv` recorded with `DM_REC` on a fresh save into the opening 3D scene (`f762` through `f1896`).

## Open

- **Intro `.ogv` cutscene flicker**: Brief screen flickering occurs during the software-decoded `.ogv` intro video (`2033/intro.ogv`, CPU-uploaded `1280x720` / `640x360` planes). Real-time 3D gameplay has no flickering.
- **Audio stutter and subtitle delay**: Voice dialogue stutters and lags behind subtitles even though AAudio reports 0 underruns across 332,000 callbacks (`48000 Hz`, 2ch, `OpenAudioOut`, 4.0 blocks queued). Testing `DM_CORE_PREEMPT=1` did not change it.
