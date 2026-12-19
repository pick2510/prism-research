# E2000002 — S-Cinetone, firmware-exact: the complete three-component definition and its a7R IVA port

- **ID:** E2000002
- **Date:** 2026-12-18
- **Claim:** Sony's S-Cinetone picture profile is defined in firmware by three separable components — a **recording gamma** (BIONZ XR CP base-curve **row 39**), a **color-reproduction matrix** (the shared **BT.709 matrix**, selector code `0x15` = backup color-mode slot `m=15`), and a **3D LUT** (factory-backup record `0x02a40005`, "slot 1") — bundled by the `PP_COLOR_MODE`/`PP_GAMMA_TYPE` selector path of [E2000001](2000001-cp-scinetone-color-param-selector-and-dram-catalog.md). The gamma and the matrix are **statically proven firmware-exact**; the LUT slot identity is a **strong inference** (the look→slot binding is written at runtime, not statically). All three are portable to the ILCE-7RM4A (a7R IVA, BIONZ X): the matrix is already latent in the a7R IVA factory backup (byte-identical to the a7R V), while the gamma and LUT are brought over from the BIONZ XR firmware and reshaped to the a7R IVA EC-gamma / 3D-LUT formats.
- **Correction (2026-12-19, [E2000003](2000003-bionz-xr-scinetone-16-axis-lmat.md)):** the matrix part of this record is **retracted**. Slot `m = 15` is not S-Cinetone's matrix. The `0x15 → m = 15` mapping had no code behind it, and its `0x1d → m = 23` anchor was wrong. The a7R V CP never reads the 24-slot table. Its colour matrix is a 16-axis hue `Lmat` (selector code `0x15` → Lmat index 1). The a7R IVA port's matrix is now the single-matrix approximation `[1023, -94, 95, -37, 1121, -60, 120, -122, 1026]` from E2000003 (a derived model, not firmware-exact). The selection fact (SCHROME keeps code `0x15`), the gamma and the LUT sections stand. The original text below is kept as written; matrix statements in it are superseded.
- **Status:** gamma = **verified-offline** (static CP row-mapper + firmware emulator, bit-exact) and white-paper-cross-checked; matrix = **verified-offline** (static CP selector, three independent paths) with the coefficients read from a factory backup; 3D-LUT slot = **strong inference** (photometric character + deterministic look byte + elimination), not a single-instruction static proof, because the look→slot binding is runtime-configured; base-ISO floor = **owner-verified from the camera**. No camera, USB, SD, or `/dev/mem` access by this analysis; no firmware, raw dumps, LUT bytes, or decompiled C committed.
- **Firmware hash / artifact configuration** (all firmware-derived, local, git-ignored; never committed; read-only):
  - BIONZ XR CP image (gamma + matrix selectors, LUT builder): `cpapp-b.bin` (ILCE-1), `16,743,272 B`, SHA-256 `5c8528f46f5a8aa49179089c82b5944ef6b260a859e30a93f53a9b46c4208b12`. Ghidra 12.2 headless, `ARM:LE:32:v7`, Thumb forced, flat base **VA = file_offset + 0x108000**; switch/aggressive-instruction/param-ID analyzers disabled (32 GiB heap). Also executed under a Unicorn harness (gamma only).
  - a7R V factory backup (matrix-table corroboration + LUT source): `CX89200_ALLLANG.bin`, `2,372,469 B`, SHA-256 `a3b036d3e1dbeeb7c6e2fc7f02d41e5fc2731b8ba8165c3ee9927d9b504a876c`.
  - a7R IVA factory backup (port matrix table): `CX88900_ALLLANG.bin`, `1,451,262 B`, SHA-256 `f3aa02b6ff5bc734cdf756b888478130f1d6927c0cab1422915df280f28855d3`.
  - a7R IVA av-cam (port 3D-LUT hardware-pack permutation): `av-cam.bin`, `17,561,044 B`, SHA-256 `44e0c17bde9477fca8e2b3b6c2b0c93f309491a78134a4ec230dceeecb9c49fa`.
  - appFw (AArch64, enum remaps): `appFw.so` (a1, `nflasha15`). Ghidra + capstone scans.
- **Source:** static disassembly (Ghidra headless), firmware emulation (Unicorn), and offline read-only Python byte scans; host tooling only. Builds on [E2000001](2000001-cp-scinetone-color-param-selector-and-dram-catalog.md), [E0505](0505-av-cam-cc-3dlut-and-ec-gamma-pipeline.md), [E2667](2667-avcam-photographic-matrix-row-selector.md).

## 1. S-Cinetone is three separable firmware components

The appFw creative-look enum `SCHROME` resolves to two imaging selectors — `PP_COLOR_MODE = 23` (`0x17`) for the color path and `PP_GAMMA_TYPE = 17` (`0x11`) for the capture gamma — plus a 3D LUT carried by the color-param descriptor (the full selector mechanism is [E2000001](2000001-cp-scinetone-color-param-selector-and-dram-catalog.md)). The three components are independent and were each pinned separately:

| Component | Firmware identity | Confidence |
| --- | --- | --- |
| Recording gamma | CP base-curve **row 39** (`GetMainGamma`), 16-bit linear input | **proven** (static + emulator, bit-exact) |
| Color matrix | selector code `0x15` → 16-axis Lmat index 1 ([E2000003](2000003-bionz-xr-scinetone-16-axis-lmat.md)); ~~backup slot `m=15`~~ (retracted) | code: proven; slot `m=15`: **retracted** |
| 3D LUT | factory-backup record `0x02a40005` ("slot 1"), 5×9×9 YCbCr | **strong inference** (runtime-bound; char + elimination) |
| Base-ISO floor | 125 | **owner-verified** from the camera |

The look's distinctive color lives in the **3D LUT**, not the matrix: the matrix is the generic BT.709 matrix shared with the 709 color mode.

## 2. Recording gamma — base-curve row 39 (proven)

**Selection chain (observation).** appFw `GAMMA_SCHROME` is `PP_GAMMA_TYPE` index 2 in the reflection list (`MOVIE 0, STILL 1, SCHROME 2, CINE1..4 3..6, ITU709 7, ITU709_800 8, SLOG2 9, SLOG3 10, HLG 11, HLG1..3 12..14, STANDARD 15`) and remaps to imaging `PP_GAMMA_TYPE = 0x11`. On the CP, the SDR row mapper `FUN_009caf26` (`PQD_Gamma_Cetus2.cpp`; reached via `FUN_007a295e → 0x9cf39c → FUN_009ca13c → FUN_009cac54 → FUN_009caf26`) selects the base-curve row as `DAT_00cc0428[PP_GAMMA_TYPE]`. `DAT_00cc0428[0x11] = 39`. (Log/HLG gammas are diverted by later overrides — `param[0x2c]==2 → row 31` S-Log3, `param[0x18] → DAT_00cc04d8` HLG, `param[0xa] → row 45` — which resolves the earlier "S-Log on an SDR row is impossible" paradox: SDR looks ride `DAT_00cc0428`, log/HLG are rerouted afterwards.)

**Curve (observation, emulator-validated).** The base curve is produced by `GetMainGamma` (`FUN_003cb8c8`, VA `0x3cb8c8`): 129 × int32 outputs on a `0..0x20000` (17-bit) scale; the differential (`SabunGamma`) stage is forced **off** for look curves (`desc[0x49]=1`), so the per-look gamma is the pure base row. A Unicorn harness that maps the CP image at `0x108000` and executes `GetMainGamma` on the real code reproduces row 39's 129 outputs **bit-exact**.

The transfer function is `f: linear [0, 65535] → output [0, 131072]`, where the 129 input abscissae are the firmware's octave-doubling positions (below), **not** uniform. Representative points (input = 16-bit linear, normalized input = `in/65535`, normalized output = `out/131072`):

| point | input (lin) | in (norm) | out (norm) |
| ---: | ---: | ---: | ---: |
| 0 | 0 | 0.0000 | 0.0000 |
| 1 | 32 | 0.0005 | 0.0076 |
| 4 | 128 | 0.0020 | 0.0243 |
| 8 | 256 | 0.0039 | 0.0447 |
| 16 | 512 | 0.0078 | 0.0848 |
| 32 | 1024 | 0.0156 | 0.1635 |
| 48 | 1536 | 0.0234 | 0.2406 |
| 64 | 2048 | 0.0313 | 0.3147 |
| 72 | 3072 | 0.0469 | 0.4435 |
| 80 | 4096 | 0.0625 | 0.5379 |
| 88 | 8192 | 0.1250 | 0.7236 |
| 96 | 12288 | 0.1875 | 0.8086 |
| 104 | 16384 | 0.2500 | 0.8581 |
| 112 | 24576 | 0.3750 | 0.9323 |
| 120 | 32768 | 0.5000 | 0.9990 |
| 128 | 65535 | 1.0000 | 0.9990 |

Shape (observation): the curve is black at input 0; it lifts shadows very steeply on the linear axis (64 of the 129 points — over half — lie in the bottom 3% of the linear range, input `0..2016` at a uniform step of 32), reaches **50% output at only ≈5.7% linear input** (point 77, input ≈3584), and **saturates to its maximum `0.99902` (130944/131072) by 50% linear input** (point 120, input 32768) and stays flat to full scale. So the curve's working range is the **lower half** of the 16-bit linear scale; the upper half is all highlight-clipped — consistent with an SDR tone curve applied to reflectance-linear input that self-clips white at reflectance ≈1.7 (no invented highlights on the port).

**Input domain (observation, exact).** Recovered by decompiling `MakeGammaPointDataTable` inside `GetMainGamma` (error string VA `0xe2f4bf`; the firmware labels the positions `MainGammaTableInput[0..128]`, descriptors at VA `0xe32546`+). The input is a **16-bit linear** value `[0, 65535]`, sampled on non-uniform abscissae tiled by **12 octave-doubling segments**: widths `DAT_003cc018` (VA `0x3cc018`) `= {32,32,64,128,256,512,1024,2048,4096,8192,16384,32768}`, starts `DAT_003cc030` (VA `0x3cc030`) `= {0,32,64,128,256,512,1024,2048,4096,8192,16384,32768}`. Per segment `s`: step `= width[s] >> shift[s]`, count `= 2^shift[s]`, abscissa `= start[s] + k*step`; the 12-byte per-curve shift vector is at `base_curve_ptr + 0x204`. Row 39 (= rows 0/1) carries shifts `{0,0,1,2,3,4,5,4,3,4,4,3}` (Σ2^shift = 128 → 129 points): `idx0 = 0`, uniform step 32 to `idx64 = 2048`, then coarsening to `idx128 = 65535`. Octave-doubling with shadow-dense spacing is the canonical way to sample a **linear** signal, confirming the domain is sensor-linear (independently: reconstructing row 31 on its own linear abscissae matches the S-Log3 OETF in mid/highlights — 0.213 vs 0.214 at idx 88, 0.654 vs 0.635 at idx 128 — diverging only in deep shadow, where Sony dropped S-Log3's 0.093 black pedestal). So row 39 is an exact function of 16-bit linear input with every sample abscissa known.

**White-paper cross-check (observation; log-reflectance domain).** The shape above is on the firmware's raw linear→output axis; the perceptual "contrast" traits Sony publishes are naturally stated in a log-reflectance / stops domain. Re-expressing row 39 against scene reflectance in stops (the render-pipeline analysis, see the groundtruth note), it matches Sony's public S-Cinetone description on every testable trait: shadow slope 0.69 vs Rec709 0.56 ("high contrast at low luminance"), highlight slope 0.76 vs 1.13 ("low contrast at high luminance"), and a knee that softens from ≈70% output ("highlight contrast lowers from the 70% video level"). The two framings are consistent — the steep lift and early white-clip on the linear axis are the same curve a stops view renders as a gentle, low-contrast highlight rolloff. The ~1.5% black is a separate pedestal stage.

## 3. Color matrix — the BT.709 matrix, code 0x15 = slot m=15 (retracted 2026-12-19)

> **Retracted by [E2000003](2000003-bionz-xr-scinetone-16-axis-lmat.md).** The "Selection" paragraph (code `0x15`) stands. The "Coefficients" paragraph does not: no CP code reads the 24-slot table, and code `0x15` selects Lmat index 1 of record `0x02a4000d`.

**Selection (observation).** `CalColorParamSlctMov` (`0x22aeec`) initializes `category = 4`, matrix `code = 0x15`, `look = 0xff`, then dispatches on `PP_COLOR_MODE`. Case `0x17` (SCHROME) sets **only** the look byte (`= 1`) and leaves `category`/`code` at their defaults. So S-Cinetone has **no bespoke per-look 3×3**: its color matrix is the default `code 0x15`. Code `0x15` is positively identified as the **BT.709** matrix by three independent static paths: (1) SCHROME defaults to it; (2) the "709" color mode (`PP_COLOR_MODE 0x15`) also falls through to code `0x15`; (3) the Cinematic/V-Log "S-Cinetone Look" override (`FUN_0022c038`, gated by `DAT_012a9be4 & 1`, default off) case 2 → code `0x15` (its siblings map to distinct codes `0x28/0x22/0x1f/0x32/0x33`). This matches Sony's statement that the base of S-Cinetone is BT.709.

**Coefficients (observation).** The selector codes `0x15..0x1d` map linearly onto the backup color-mode table's B-block slots `m = 15..23`; validated at the far end — code `0x1d → m = 23` = S-Gamut3.Cine anchor `[1063, -5, -34, -55, 1048, 31, 0, -190, 1214]` (exact). So code `0x15 → m = 15`: Q10 **`[963, 86, -25, -31, 1133, -78, -24, -322, 1370]`** (each row sums to 1024). The matrix is **byte-identical between the a7R V and a7R IVA** (shared 61 MP sensor); the ILCE-1 differs (different sensor), so the matrix must be read from the a7R V/IVA backup, not the a1 CP. In `CX88900_ALLLANG.bin` (a7R IVA): table base `T = 0x32e50`, modes 0–14 at `T+0x200+0x12·m`, modes 15–23 at `T+0x1100+0x12·(m-15)`; slot 23 at file `0x033fe0` matches the S-Gamut3.Cine anchor, confirming the layout. These are working-space color-reproduction matrices (row-sum 1024), **not** sensor→primary conversions, so identifying the slot by a computed `M_SG3C→709·B8` fails (wrong model) — the code→`m` mapping is the correct route. The matrix is gentle (diagonal 963/1133/1370, slight desaturation), consistent with S-Cinetone's natural color; an earlier analytical fit's matrix (diagonal ≈ 1739) was oversaturated.

## 4. 3D LUT — factory-backup record 0x02a40005, "slot 1" (strong inference)

**Mechanism (observation).** The color-param descriptor byte selects a 3D LUT: group `= (b>>5)&3`, entry `= b & 0xf`. Group 0 → a full-LUT slot (mode 1); the four full-LUT slots are backup records `0x02a40004..0x02a40007` (registration chain: region-pointer table CP-file `0xe699c0` / VA `0xf719c0` pairs 19 region VAs with 19 backup IDs `0x02a40000..0x02a40012`; the LUT slots are entries 4–7, moved by `FUN_0046ece0 → FUN_004baa80` as a verbatim backup→region memcpy). The backup is a keyed **BK4** container; in `CX89200_ALLLANG.bin` (second concatenated container, base `0xef000`) namespace `0x2a4` has 19 records; slot offsets: `0x02a40004 @0x1b9b2c`, **`0x02a40005 @0x1ba030`**, `0x02a40006 @0x1ba534`, `0x02a40007 @0x1baa38` (each `0x500` = 3 × 405-byte planar YCbCr: ΔY `@+0`, ΔCb `@+0x195`, ΔCr `@+0x32a`, signed bytes, the `Create3DLUT` mode-1 format from [E0505](0505-av-cam-cc-3dlut-and-ec-gamma-pipeline.md)).

**Why slot 1 (inference).** The look→slot binding is in CP config `0x12aade4` (= backup record `0x02a40001`, offsets `+0x150/0x152/0x154/0x15e`), which is `0xff` (unbound) in the firmware template with **no static writer** — it is written at runtime when the Picture Profile is applied from the AP. So the slot cannot be closed by a single static instruction. Slot 1 is identified by elimination + photometric character: decoded as a 5×9×9 grid (`idx = 81·iY + 9·iCb + iCr`), slot 1's ΔY by luma 0–4 = `+1.2, +1.2, −1.4, −6.0, −12.7` (shadow lift + highlight pulldown = soft rolloff), outward-chroma projection ≈ `−5.1` (desaturation), neutral axis exactly 0 (well-formed). Cross-slot RMS / desaturation: slot 0 `3.0 / −1.7` (subtle), **slot 1 `8.9 / −5.1` (cinematic)**, slot 2 `71.6 / +41` (extreme boost), slot 3 `0 / 0` (identity = Standard). Only slot 1 is the soft-highlight + muted-chroma signature, and SCHROME's deterministic look byte `= 1` is consistent with it. This is corroboration, not static proof.

**Raw bytes are not committed** — only the location, format, and photometric character, consistent with the firmware-bytes boundary.

## 5. Base-ISO floor — 125 (owner-verified)

appFw defines `PRM_HAITA_model_diff_{iso_sensitivity_min, normal_iso_range_min}_{still, movie}_in_gamma_schrome` (and PP-scoped variants), with the enum `{NOT_SET, ISO 100, 125, 320}` — so SCHROME gamma raises the base/min ISO, with separate sensitivity-floor vs normal-range-floor and separate still vs movie. The scalar values are resolved at runtime from the HAITA parameter DB **by numeric ID** (the reflection tables carry names + type tags only; `refFns = 0`, no code references), so they are **not statically reachable**. The value was **owner-verified from the camera: base ISO 125** (middle of `{100, 125, 320}`); the still/movie and floor-type granularity were not separately broken out.

## 6. a7R IVA port — how each component maps

- **Matrix (superseded, see E2000003 §5):** the port now uses the single-matrix approximation `color_q10 = [1023, -94, 95, -37, 1121, -60, 120, -122, 1026]`. Original text, retracted: no injection needed — slot `m = 15` is already present and byte-identical in the a7R IVA backup; the port is a slot selection (`color_q10 = [963, 86, -25, -31, 1133, -78, -24, -322, 1370]`).
- **Gamma:** row 39 is resampled from the BIONZ XR 16-bit-linear octave grid onto the a7R IVA EC-gamma record-31 knot grid (the same linear-knot class, [E0505](0505-av-cam-cc-3dlut-and-ec-gamma-pipeline.md)) via an S-Log3 reflectance bridge (`k = 5.02e-5`, from the a1's own row 31) — a well-defined linear→linear resample, not a blind one. 96 × uint16, white `0xFFC0`, ~75 active knots then the firmware hard-clip to white (reflectance ≈ 1.7, so no highlights are invented).
- **3D LUT:** the slot-1 planar YCbCr deltas are hardware-packed to the a7R IVA `lut3d_hw[405]` format — `word32 = ((ΔY & 0x7f) << 16) | ((ΔCb & 0x7f) << 8) | (ΔCr & 0x7f)` placed at `lut3d_hw[perm[n]]`, where `perm` is the `uint16[405]` permutation at `av-cam.bin` file offset `0x91b604` (verified a permutation of `0..404`); the planar↔packed round-trip is exact.

The assembled preset (gamma + matrix + LUT) is firmware-exact for the matrix and gamma and firmware-derived for the LUT; it is a host-side artifact, delivered outside the frozen `mods/` tree and outside this repository (see [E2000001](2000001-cp-scinetone-color-param-selector-and-dram-catalog.md) for the gated a7R IVA delivery and its hardware-untested status).

## 7. Committable firmware-byte-free approximation (gamma + LUT fits)

The exact gamma (129 int32) and 3D LUT (1215 signed bytes) are firmware-derived and are not committed or distributed (§Boundaries). For an open, in-repository build, each was replaced by a **derived analytic model** that contains no firmware bytes — the same category as the repository's existing parametric look presets. These are **approximations, not firmware-exact**; the exact tables remain release-only assets. The matrix needs no fit (its 9 Q10 values are camera-tuning constants, already stated in §3). *(Superseded: the matrix is the single-matrix Lmat approximation of [E2000003](2000003-bionz-xr-scinetone-16-axis-lmat.md), `data/2000003-scinetone-lmat-approx.json`, itself a derived model.)*

**Gamma fit** (`data/2000002-scinetone-gamma-fit.json`): a monotone 3-term saturating model on normalized 16-bit-linear input `x`,

```
y = ymax · Σ aᵢ·(1 − exp(−(x/sᵢ)^pᵢ))   for x < 0.5 ;   y = ymax for x ≥ 0.5
```

with `ymax = 0.99902`, clip `x = 0.5`, and terms `(a,s,p) = (0.78643, 0.055997, 1.13368)`, `(0.065088, 0.204901, 4.77365)`, `(0.148482, 0.393727, 4.52286)` (a₃ = 1 − a₁ − a₂). Error vs the exact row 39: **RMS 3.55, max 7.45 codes/1023** (0.35% / 0.73%), monotone throughout; the only notable deviation is at the knee.

**LUT fit** (`data/2000002-scinetone-lut-fit.json`): the slot-1 field is nearly rank-1 in luma (one chroma pattern scaled by brightness, 93–95% of energy) and smooth in chroma (82% low-frequency), but the chroma pattern is **hue-selective and non-affine** — an affine (matrix-equivalent) transform captures only R² ≈ 0.50–0.64, so the LUT does **not** reduce to a few parameters the way the gamma does. The smallest faithful model is a **per-luma (iY = 0..4) degree-4 2-D polynomial in centered chroma** (`cb = iCb−4`, `cr = iCr−4`), 15 terms × 5 luma × 3 channels = **225 coefficients**. Error vs the exact slot-1 deltas: R² = 0.976/0.918/0.961 (ΔY/ΔCb/ΔCr), residual max 6.0/8.3/6.6 codes; the residual concentrates at the saturated chroma-plane corners (where the hue-selectivity lives), negligible in the low/mid-chroma region.

**Render validation (observation).** Applying EXACT (row-39 interp + exact LUT deltas) and APPROX (the two fits above) through one identical pipeline — inverse standard base curve → S-Cinetone gamma → Rec.709 YCbCr → trilinear 3D-LUT delta → RGB — on real photographs and synthetic edge-case charts, the per-channel difference is **≤ 9/255 (~3.5%) at the worst pixels and ~1/255 (~0.5%) mean**. The maxima fall on fully-saturated colors (the LUT fit's weak corners) and the highlight-clip region (the gamma fit's knee); skin, shadow, and mid-tones are negligible (≤ 6/255). EXACT and APPROX are visually indistinguishable without amplification. So the committable triplet — **8-parameter gamma + 9 matrix constants + 225-coefficient LUT** — is a faithful, firmware-byte-free stand-in; the exact tables earn their keep only for pixel-accurate near-saturated rendering.

## 8. Confidence ledger

- **Proven (static + emulator):** the gamma is base-curve row 39 (`DAT_00cc0428[0x11]`, `GetMainGamma` reproduced bit-exact); its input domain is 16-bit linear with the firmware-defined octave abscissae; the matrix is the BT.709 matrix (code `0x15`, three independent selection paths) and SCHROME sets no bespoke 3×3.
- **Retracted (2026-12-19, E2000003):** matrix code `0x15 → m = 15` (validated at the `0x1d → m = 23` anchor); the Q10 values are read from a read-only factory backup (tuning constants).
- **Strong inference (not single-instruction proof):** the 3D LUT is slot 1 (`0x02a40005`) — the binding is runtime-written, identified by photometric character + deterministic look byte + elimination of slots 0/2/3.
- **Owner-verified from the camera:** base-ISO floor 125.
- **Retracted along the way:** `cpImg.dat` as the catalog source (it is OSD); backup record `0x02a40000` as a gamma curve (it is a sparse coefficient block); the appFw `SELECT_LUT_SDR_S_CINETONE` enum as corroboration (it drives the monitoring/Gamma-Display-Assist `.cube` path, a different subsystem); and an earlier oversaturated analytical matrix fit.

## Boundaries

Host tooling only: Ghidra headless on a read-only, git-ignored CP image; a Unicorn harness executing the CP gamma code on that image; and offline read-only Python byte scans/diffs of read-only, git-ignored factory backups (`CX89200_ALLLANG.bin`, `CX88900_ALLLANG.bin`) and the a7R IVA `av-cam.bin`. No camera, USB, SD, or `/dev/mem` access by this analysis (the base-ISO value was read from the camera by the owner, recorded here as a datum). No firmware, raw dumps, 3D-LUT bytes, or decompiled C is committed — only addresses, register/struct layouts, the plain-English selection contract, and matrix coefficient values that are camera-tuning constants (not copyrightable code). The derived analytic fits of §7 (the gamma formula and the LUT polynomial, in `data/`) are committable mathematical models that contain no firmware bytes; the exact 129-point gamma table and the 1215-byte 3D-LUT field are firmware-derived and remain release-only assets, not committed anywhere.
