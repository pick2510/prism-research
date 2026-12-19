# E2000001 — BIONZ XR CP: the S-Cinetone color-param path is a look selector into a boot-assembled DRAM catalog, not a plain backup matrix slot

- **ID:** E2000001
- **Date:** 2026-12-18
- **Claim:** In the BIONZ XR imaging co-processor (CP) firmware, the matrix-side picture-profile selection `CalColorParamSlctMov` dispatches on `PP_COLOR_MODE` and gives S-Cinetone (`PP_COLOR_MODE 23`, `SCHROME`) a **unique case** that sets a distinct color-param descriptor byte. A downstream consumer turns that descriptor into a **pointer into a color-param catalog that lives above the CP image in DRAM** (i.e. assembled at boot from factory data), with ~0x500-byte entries. The exact S-Cinetone 3x3 color transform is therefore **not** a labelled slot in the static firmware; it is a boot-assembled catalog entry (matrix + gamma + 3D LUT bundled). This note records the static addresses and the selection contract; it does **not** claim the coefficient values, which are not reachable from the static image alone.
- **Status:** verified-offline for the static disassembly facts (Ghidra headless on the CP image and a byte scan of one factory backup); the "look → catalog entry" mapping to concrete coefficients is **open** (requires a running CP or a factory-backup read at the boot-assembled offset). No camera, USB, or SD access; no firmware, dumps, or decompiled C committed.
- **Firmware hash / artifact configuration:**
  - CP image: `cpapp-b.bin` (ILCE-1 CP application, BIONZ XR), `16,743,272 B`, SHA-256 `5c8528f46f5a8aa49179089c82b5944ef6b260a859e30a93f53a9b46c4208b12`. Firmware-derived, local/git-ignored; not committed. Loaded read-only in Ghidra 12.2 headless as `ARM:LE:32:v7`, **Thumb forced**, flat base **VA = file_offset + 0x108000** (so VA `0x108000`..`0x10ffb67`); the decompiler switch analyzer, ARM aggressive instruction finder, parameter ID, call-convention ID, and shared-return analyzers were disabled to avoid forced-Thumb-over-data corruption (32 GiB Java heap).
  - Factory backup scanned (matrix-table corroboration only): `CX89200_ALLLANG.bin` (ILCE-7RM5 / a7R V backup language block), `2,372,469 B`, SHA-256 `a3b036d3e1dbeeb7c6e2fc7f02d41e5fc2731b8ba8165c3ee9927d9b504a876c`. Firmware-derived, local/git-ignored; not committed. Read-only byte scan only.
- **Source:** static disassembly (Ghidra headless) and an offline Python byte scan; host tooling only.

## Chain from the picture-profile UI to the CP matrix selector

Observation (prior, cross-validated — see [E2667](2667-avcam-photographic-matrix-row-selector.md), [E9246](9246-cp5-8257-live-cc-tuning-and-color-mode-structure.md)): the appFw S-Cinetone creative-look enum (`SCHROME`) maps to imaging parameters `PP_COLOR_MODE = 23` and `PP_GAMMA_TYPE = 17`. The CP consumes `PP_COLOR_MODE` and `PP_GAMMA_TYPE` as separate selectors — one for the color transform, one for the capture gamma.

The two CP selector entry points, located by their debug error-string build sites (the strings are assembled with `movw`/`movt`, so raw string-VA search does not find the references; the immediate builders were found with a raw-encoding scan):

| Selector | Entry | Keys on | Builds err string at |
| --- | --- | --- | --- |
| `CalColorParamSlctMov()` (movie color param) | `0x22aeec` | `color_mode` at `*(ctx+0x17)` | `0x22babe` → VA `0xe00507` |
| `CalColorParamSlctStl()` (stills color param) | `0x22b686` | same shape | `0x22b6c6` → VA `0xe005b2` |
| `job_EC_CalcCaptureGamma()` (capture gamma) | `0x2ee4e0` | `PP_GAMMA_TYPE`, modulated by `PP_COLOR_MODE` | `0x...` → VA `0xe19a7e` |

## `CalColorParamSlctMov` — the primary color-mode switch (observation)

At `0x22b056` the function loads `r11 = *(ctx+0x17)` (= `PP_COLOR_MODE`) and dispatches `cmp r11,#0x2b; tbh [pc,r11]` through a 44-entry half-word jump table based at `0x22b05a`. Decoded targets (selected):

| `PP_COLOR_MODE` | meaning | case target |
| --- | --- | --- |
| 3, 4 | default | `0x22b0b2` |
| 5, 6, 7 | MOVIE / STILL / CINEMA | `0x22b168` |
| 8, 11, 37 | BW6 / SGAMUT3_CINE / (shared) | `0x22b190` |
| 9 | SGAMUT7 | `0x22b3a4` |
| 10, 22 | SGAMUT3 / BT2020 | `0x22b7ce` |
| 21 | 709 | `0x22b3b2` |
| **23** | **SCHROME (S-Cinetone)** | **`0x22b3d6` — unique** |

Each case writes a small **color-param descriptor** on the stack frame (bytes at `[r7-0x1d]`, `[r7-0x1e]`, `[r7-0x1f]`; defaults set at entry are `0, 0, 0xff`). The S-Cinetone case `0x22b3d6` sets `[r7-0x1f] = 1` (its distinguishing "look" marker) and leaves `[r7-0x1d] = 0`, `[r7-0x1e] = 0`, then joins the common tail at `0x22b7cc`, bypassing the secondary switch at `0x22b2a6`. For comparison, the shared BW6/SGAMUT3_CINE case `0x22b190` sets `[r7-0x1d] = 2`, `[r7-0x1e] = 6` — i.e. two color modes that use *different* final matrices (B&W vs S-Gamut3.Cine) share one descriptor pair, so the descriptor bytes are a **category key, not the final per-mode matrix index**.

At finalization (`0x22b8ae`), `FUN_0022c038` may overwrite the descriptor from `*(ctx+0x16c)` (a cinematone/look field, range 1..10, guarded by `DAT_012a9be4 & 1`); the resulting descriptor bundle is written to the output struct `*(ctx_out+8)` at `[+0]..[+0xa]`, mirrored to the develop struct at `+0x344..+0x34b` and `+0xd4`, and 6 words of it are copied to develop `+0x88`.

## Descriptor → catalog pointer (observation)

`FUN_00228d9c` (store site `0x229014`, `ldrb [r2,#0x345]`) consumes the descriptor byte and resolves a **pointer**, stored at output `+0x184`:

- group `= (byte & 0x7f) >> 5`, entry `= byte & 0xf`.
- group 1: `ptr = entry * 0xa2 + 0x1530cb3`.
- group 0: switch over entry → `{0x152fdb3, 0x15302b3, 0x15307b3, 0x1530cb3}` (step `0x500`).

These pointer targets (`0x152fdb3`..) lie **above the CP image end (`0x10ffb67`)** — they are DRAM addresses, not static image contents. Inference: the color-param catalog they index is **assembled into DRAM at boot** from factory data; each entry is ~`0x500` bytes (far larger than an 18-byte 3x3 matrix), i.e. a bundle (matrix + CC tuning + gamma + LUT references), consistent with the repo ISP plan recording that S-Cinetone and Cine uniquely carry a 3D LUT on top of matrix + gamma.

## Backup matrix table corroboration (observation)

A byte scan of `CX89200_ALLLANG.bin` for Q10 3x3 matrices (per-row sum ~1024) around the known color-matrix table base `T = 0x1b7620` (see E2667) finds the 24 base color-mode rows plus **6 additional rows at `T+0x332, T+0x344, T+0x356, T+0x368, T+0x37a, T+0x38c`**. The first two (`T+0x332`, `T+0x368`) match E2667's "selector 24" and "selector 25" override sources exactly; the rest are the adjacent override/blend rows. Coefficient values are factory calibration data and are not reproduced here. This is an 18-byte-stride matrix table — structurally distinct from the `0x500`-stride DRAM catalog above — so the DRAM catalog is not a straight copy of this table.

## What this does and does not establish

- **Established (static):** S-Cinetone is `PP_COLOR_MODE 23`; it has a dedicated CP case; it is handled as a *look* (descriptor marker `[r7-0x1f]=1`) rather than sharing a plain color-mode matrix slot; the descriptor is resolved to a boot-assembled DRAM color-param catalog entry by a fixed pointer formula.
- **Inference (supported, not proven):** S-Cinetone's color transform, gamma, and 3D LUT are bundled in one such catalog entry.
- **Open:** the concrete S-Cinetone 3x3 / gamma / LUT coefficients. They are not reachable from the static image because the descriptor→catalog index is runtime-state dependent and the catalog is assembled from factory data at boot. The two clean sources are a running BIONZ XR CP (repo `a6700-cp` frontier; the available ILCE-1 full-system emulator boots only the AP, not the CP imaging core) or a factory-backup read at the boot-assembled catalog offset.

## Capture-gamma selector decoded (observation)

`job_EC_CalcCaptureGamma` = `FUN_002ee4e0` is fully decoded. Signature `(param_1 gamma_enum, param_2 PP_COLOR_MODE, param_3, param_4, param_5, *param_6 record_idx, *param_7 curve_code)`; defaults `record_idx = 0`, `curve_code = 0xff`; an unmatched `param_1` writes the debug string `"Unexpected Gamma Selection"` (build VA `0xe19a7e`). The switch (observation), producing `(record_idx, curve_code)`:

| `param_1` | record_idx | curve_code | note |
| --- | --- | --- | --- |
| 0 | 2 | 0x51 | |
| 0x0a | 0x0d / 1 | 0x50 / 4 | gated by `cRam012ee5cb` |
| 0x16 | 1 | 0x04 | |
| 0x18 | 4 | 0x20 | (Cine1-class order) |
| 0x19 | 5 | 0x21 | |
| 0x1a | 6 | 0x22 | |
| 0x1b | 7 | 0x23 | |
| 0x1c | 9 | 0x47 | |
| 0x1d | 8 | 0x43 | |
| 0x1f | 0x0b / 0x0c | 0x53 / 0x54 | `0x0c`/`0x54` only when `PP_COLOR_MODE ∈ {11,19,20}` (S-Gamut3.Cine etc.) |
| 0x20–0x23, 0x2d | 0x10 | 0x57 | |
| 0x24 | 0x11 | 0x64 | |

At the caller `FUN_002e6484` (call site `0x2e69aa`), `param_2` is the color context's `+0x200` word and the results are stored to the develop struct: **`record_idx → +0x9e4`, `curve_code → +0x9e8`**. A later stage consumes `record_idx` to fetch the actual sampled curve from a backup-loaded gamma-table array (the backup holds many monotonic uint16 curves). So, exactly as for the matrix, the selection *contract* is static but the concrete S-Cinetone curve is runtime-gated: it needs both the appFw `PP_GAMMA_TYPE → param_1` remap (not yet located; the appFw value recorded elsewhere as 17/0x11 is **not** a case here, so a remap sits in between) and the record-index→table resolution.

## 3D-LUT builder decoded (observation)

The CP CC 3D-LUT builder is `Create3DLUT` = `FUN_00229560` (debug string `"CC: Create3DLUT 0x%X > 0x%X Level %d"`, VA `0xe002e2`). It reads the **source LUT from the catalog pointer** `pcVar18 = *(out_struct + 0x184)` — exactly the pointer `FUN_00228d9c` computed into the DRAM catalog — and packs it into the `0x654` (1620 B = 405×4) destination bank via the 405-entry permutation table at VA `0xd8fd88` (a second copy is at `0xd9774c`; av-cam's equivalent was `0x63e69238`). Source layout, keyed by LUT mode byte `*(out_struct+0x188)`:

- **mode 1 — full 3D LUT:** three planar 405-byte arrays of signed deltas at source `+0`, `+0x195`, `+0x32a` (Y, Cb, Cr).
- **mode 2 — chroma LUT:** two planar 81-byte arrays (9×9) at source `+0` and `+0x51`, Y-independent.

The packer applies the same Q14 YCbCr constants as the av-cam CC LUT (E0505): `0xd17, 0x6eb, 0x3f45, -0x71e, …`. So the whole S-Cinetone LUT path is mapped, but its source bytes sit in the boot-assembled DRAM catalog (`0x152fdb3` full LUTs, step `0x500`; `0x1530cb3 + k*0xa2` chroma LUTs) — no static loader references that region, so the per-look LUT bytes are runtime-gated like the matrix and gamma. Candidate pre-packed `0x654` LUT banks do exist in the factory backup (chroma-form, Y=0, clustered near offset `0x09bafc`), a lead for the dynamic route but not statically tied to S-Cinetone.

## Ruled out as the catalog source (observation)

The CP data blob `cpImg.dat` (same `nflasha8` partition, `1,767,680 B`, SHA-256 not recorded here) was scanned offline for Q10 3x3 matrices (per-row sum ~1024): **zero** candidates. So the DRAM catalog is not a verbatim copy of a matrix table held in `cpImg.dat`; the Q10 color matrices live in the factory backup (the 24 base rows + 6 override rows near `T = 0x1b7620`), and the DRAM catalog is an indexing/parameter layer assembled over them. This narrows the open question to "which backup row(s) the S-Cinetone catalog entry resolves to", which remains runtime-state dependent.

## appFw side: S-Cinetone is a built-in SDR 3D LUT look (observation)

The ILCE-1 application framework `nflasha15_unpacked/lib/appFw.so` (ELF AArch64, stripped, `87,727,872 B`, SHA-256 `3363623b38b6b90432ca21ba11278a8fde21023c634a9ac19058986037683323`; rich telemetry/debug strings) names the S-Cinetone components explicitly:

- Color mode: `SETTING_PICTUREPROFILE_COLORMODE_SCHROME`.
- Gamma: `SETTING_PICTUREPROFILE_GAMMA_SCHROME`.
- Look LUT: `SELECT_LUT_SDR_S_CINETONE`, one member of the built-in SDR-LUT selection enum `SELECT_LUT_SDR_{STANDARD, STILL, 709TONE, ITU709, S_CINETONE, USER1..16}` (an HDR sibling set `SELECT_LUT_HDR_*` also exists). A boolean `b_isLutDataEmbedded` and the user-LUT `.cube` machinery (`cube_file_*`, path format `%s/LUT%03d.cube`) share one path; the built-in look LUT data is embedded binary referenced by the integer enum, not a named `.cube` (the named cubes `r709/S709/SL3SG3Cto*` are the Gamma-Display-Assist conversion LUTs).
- Also present: `CINEMATIC_MODE_LOOK_{CLASSIC, S_CINETONE, CLEAN, MISTY, MELLOW, MONOCHROME, USER1..}`, `PID_SET_CINEMATONE_MODE` (the Cinematic-Vlog look family and the cinematone-mode parameter — the CP's `*(ctx+0x16c)` field).

Inference (firmware-structure-grounded, not proven): S-Cinetone = a base color matrix + a base capture gamma + the dedicated embedded S-Cinetone SDR **3D LUT**, which carries the look. This matches the CP descriptor, where SCHROME sets only the look-flag (`[r7-0x1f]=1`) and leaves the matrix-category bytes (`[r7-0x1d]=[r7-0x1e]=0`) at their defaults, whereas a genuine wide-gamut mode such as S-Gamut3.Cine sets non-default category bytes (`2, 6`). So the earlier "which of the 30 matrix slots" framing is likely the wrong question for S-Cinetone: its matrix is probably the base/standard matrix, and the 3D LUT is the distinctive asset. Extracting the exact embedded LUT bytes remains open (needs appFw.so disassembly to resolve the embedded-LUT resource pointer, or a runtime capture).

## LUT source data located in the factory backup (observation)

`cpImg.dat` is OSD/GUI data (`CpApp::OsdTransferIf` strings), not the catalog. The catalog is assembled at CP boot (`Backup_init_cpapp`) from the factory backup, and is **not** a verbatim memory-map of any file at a single base (tested: no plausible base yields valid planar-LUT structure; catalog group-0 stride `0x500` differs from the backup's packed `0x4bf`). But the **LUT source data itself is present in the backup** `CX89200_ALLLANG.bin`: a large array of full 3D-LUT source blocks of exactly `0x4bf = 1215 B = 3×405` (three planar 405-byte signed-delta planes, the `Create3DLUT` mode-1 layout), many of them back-to-back at `0x4bf` stride, through the color-calibration region (from ~`0x1cbc` onward, dense clusters e.g. `0x0227e3`+`0x4bf`, `0x04b13b`+`0x4bf`, `0x066c44`/`0x067103`, `0x073750`/`0x073c0f`, `0x1464e7`/`0x1469a6`), alongside chroma (2×81) LUTs. These are genuine firmware 3D LUTs, directly readable.

### Catalog slots are backup-backed regions (registration chain, observation)

The four group-0 full-LUT slots are not filled by any immediate-addressed writer (verified: a reliable full-binary movw/movt scan finds the slot bases `0x152fdb3/0x15302b3/0x15307b3/0x1530cb3` referenced **only** by the selector/reader at `0x228e0e/0x228e24/0x2290f2/0x229050`). They are registered as backup-backed memory regions:

- A const config table at VA `0xf719c0` holds 19 region pointers; **entries 4–7 are exactly the four LUT slots** (`0x152fdb3`, `0x15302b3`, `0x15307b3`, `0x1530cb3`). It also carries the `0x12aade4` flag the selector tests, and several `0x150xxxx`/`0x12axxxx` globals.
- A parallel table at VA `0xf71a10` holds 19 backup-record IDs `0x02a40000`–`0x02a40012`. Pairing is positional, so the four LUT slots map to backup records **`0x02a40004`, `0x02a40005`, `0x02a40006`, `0x02a40007`**.
- `FUN_0046ece0` (called from `0x6a560a`) registers the pair of tables (count `0x13`=19, context `0x12b49e4`, name-string `0xdff886`); it dispatches to `FUN_004baa80`, a per-ID locked apply-loop (`0x554494`/`0x5547dc` lock/unlock via mutex table `0x108e518`, per-entry handler `FUN_00aca4ee`) that moves each record between the factory backup and its registered region.

So the genuine S-Cinetone 3D-LUT source is one of backup records `0x02a40004`–`0x02a40007` (full 3D LUTs, `3×405` planar), loaded at boot into the fixed CP DRAM slots and consumed by `Create3DLUT`.

### Backup container decoded; the four LUT records located (observation)

The CP backup is a `BK4` keyed container. The firmware-shipped image (`CX89200_ALLLANG`, a template) holds **two concatenated `BK4` containers** (signatures at `0x0c` and `0xef00c`); the color namespace lives in the second (base `0xef000`). Container layout: `+0x0c` signature, `+0x10` u32 namespace-count, `+0x100` namespace index (per-ns `{u16 maxidx, u32 record-base}`), then a descriptor table (`6 B` each: `{u16, u24 offset, u8 type}`); record data at `BASE + offset + {4 if type==0, 2 if type==0xff, else 0}`, size = `type` or `u16 at BASE+offset`. Namespace = `id>>16`, index = `id&0xffff`.

Namespace `0x2a4` (second container) has exactly 19 records, matching the registration table. The four full-LUT slots resolve to file offsets in `CX89200_ALLLANG`:

| Slot | Backup ID | File offset | Size | Content (3×405 planar signed-delta) |
|---|---|---|---|---|
| 0 | `0x02a40004` | `0x1b9b2c` | `0x500` | Y flat, Cb/Cr ±16 — mild chroma-only |
| 1 | `0x02a40005` | `0x1ba030` | `0x500` | Y −51..+16 (shadow pull), moderate Cb/Cr — tonal+chroma (cinematic) |
| 2 | `0x02a40006` | `0x1ba534` | `0x500` | strong positive Y/Cb/Cr |
| 3 | `0x02a40007` | `0x1baa38` | `0x500` | all-zero — identity (Standard/off) |

These are genuine firmware 3D LUTs (`0x4bf`=3×405 used, padded to `0x500`), loaded verbatim at boot into the catalog slots and consumed by `Create3DLUT`. (Record `0x02a40001` at `0x1b7620`/`0x2000` is the companion descriptor/config block, mapped to global `0x12aade4`.)

### The look→slot binding is runtime-configured, not static (boundary)

The selector maps `PP_COLOR_MODE` via a `tbh` table at `0x22b056`; **index 23 (SCHROME) → `0x22b3d6`**, which deterministically sets the per-mode look byte `[r7-0x1f]=1` → output struct `+2`. But the LUT-entry descriptor the catalog reader consumes is output `+4`, loaded (selector prologue `0x22afb8`) from config bytes `0x12aade4 + {0x150/0x152/0x154/0x15e}` (= backup region `0x02a40001`), selected by runtime state `[r4+0x34]`/`[sb+3]`. In the firmware template those bytes are `0xff` (unbound), and no static CP writer sets them (verified) — the per-look slot binding is written at runtime from the AP Picture Profile layer.

**Net:** the four genuine S-Cinetone-class 3D-LUT datasets are fully in-hand as firmware backup records at the offsets above; S-Cinetone is **slot 1 (`0x02a40005`, file `0x1ba030`)** by strong inference (the only tonal+chroma "cinematic" LUT; SCHROME's deterministic look index is 1; slot 3 is the identity/Standard LUT). This slot identification is an inference from LUT character + the deterministic look byte, not a static proof, because the definitive look→slot byte is runtime-configured.

### AP-side (appFw.so): the `SELECT_LUT` enum is a different feature (correction)

`appFw.so` (ILCE-1 AP, AArch64, `.text`@`0x1364490`, strings 1:1 with VA) carries a static enum value↔name table (`0x4d88e00`) giving `SELECT_LUT_SDR_S_CINETONE` = 1, etc. But following the `send_lut`/`send_lut_procam` path (`sequence_select_lut`, built-in handler `0x2ac67c4`) shows this `setting_select_lut_*` enum drives the camera's **"Select LUT" / Gamma-Display-Assist monitoring-LUT feature**, which loads `.cube` files (`SL3SG3tos709.cube`, `S709.cube`, `r709.cube`, user LUTs `/Private/Sony/PRO/LUT/LUT%03d.cube`) from `/usr/data/lut` — **not** the Picture Profile "S-Cinetone" (SCHROME) creative color mode. So the appFw `SELECT_LUT` path does **not** corroborate the PP→CP-slot binding; the matching "index 1" was coincidental across two unrelated subsystems.

### Why the proof cannot be closed from this firmware (boundary)

The PP S-Cinetone pipeline is CP-side: `CalColorParamSlctMov` (SCHROME) → LUT descriptor `output+4`, loaded from CP config `0x12aade4 + {0x150/0x152/0x154/0x15e}` (backup region `0x02a40001`). In the firmware template those bytes are `0xff` (unbound) and no static CP writer sets them — the PP-look→slot binding is written at runtime when a Picture Profile is applied, and is absent from the shipped image. The AP side that writes it is the Picture-Profile-apply path (distinct from `SELECT_LUT`), which has not been shown to carry a static look→slot constant either. Net: **slot 1 (`0x02a40005`, file `0x1ba030`) remains a strong inference** — from the CP-side LUT character (only tonal+chroma "cinematic" full LUT; slot 3 = identity/Standard) and SCHROME's deterministic look byte `[r7-0x1f]=1` — but a *closed* static proof of the exact slot is not obtainable from this template, because the definitive binding is runtime state.

### Slot-1 decode + plausibility (observation)

Decoding record `0x02a40005` as a 5×9×9 YCbCr delta LUT (idx = `81·iY + 9·iCb + iCr`) shows behavior matching S-Cinetone's documented character, and a well-formed LUT:
- **Tone**: mean dY by luma level 0→4 = `+1.2, +1.2, −1.4, −6.0, −12.7` — slight shadow lift, strong highlight pulldown (soft highlight rolloff / reduced contrast).
- **Chroma**: mean outward-chroma projection `−5.12` (desaturates toward neutral), strongest in highlights; dCr most negative in highlights (−8.1, tames reds).
- **Neutral axis preserved**: on `iCb=iCr=4` all deltas are exactly 0 (grays stay colorless) — a correctness signal of a real creative LUT.

Cross-slot: RMS delta / outward-chroma projection = slot0 `3.0 / −1.7` (subtle chroma-only, luma flat), **slot1 `8.9 / −5.1` (cinematic: soft highlights + desaturation)**, slot2 `71.6 / +41.0` (extreme saturation boost — not cinematic), slot3 `0.0 / 0.0` (identity/Standard). Only slot 1 combines the soft-highlight tone curve and muted chroma of S-Cinetone. This is independent photometric support for the slot-1 identification (still an inference, not a runtime-confirmed proof).

### Gamma selector switch + matrix selection decoded (observation)

**Gamma selector `FUN_002ee4e0`** switch on `param_1` (CP gamma enum = `develop[0x680]`) → `(record_idx=*param_6, curve_code=*param_7)`; defaults `(0, 0xff)`:
`case 0→(2,0x51)`, `0xa→(0xd,0x50) or →0x16`, `0x16→(1,4)`, `0x18→(4,0x20)`, `0x19→(5,0x21)`, `0x1a→(6,0x22)`, `0x1b→(7,0x23)`, `0x1c→(9,0x47)`, `0x1d→(8,0x43)`, `0x1f→(0xb,0x53)` (or `(0xc,0x54)` when `PP_COLOR_MODE ∈ {11,18,19,20}`), `0x20-0x23→(0x10,0x57)`, `0x24→(0x11,0x64)`; default → "Unexpected Gamma Selection". `record_idx→develop+0x4f2`, `curve_code→+0x4f4`. **Remap open**: `develop[0x680]` is copied from `src[0x3e8]` (`FUN_002eaf5c`), an upstream struct-copy chain — the `PP_GAMMA_TYPE → param_1` map is runtime-fed, not a local switch. Gamma curve table lives at DRAM `0x6458443c` (above the image), i.e. boot-assembled/backup-backed like the LUTs.

**AP-side gamma enum pinned; SCHROME→CP case inferred.** `appFw.so` holds an ordered PP-gamma value-name list (reflection block `setting_pictureprofile_gamma0`): `MOVIE(0), STILL(1), SCHROME(2), CINE1(3)…CINE4(6), ITU709(7), ITU709_800(8), SLOG2(9), SLOG3(10), HLG(11), HLG1-3(12-14), STANDARD(15)` — so **S-Cinetone = PP-gamma index 2** (`GAMMA_SCHROME`, confirmed `=S-Cinetone` via `GAMMA_SCINETONE_MSG`; its PP ISO sensitivities are exactly `100/125/320`, cross-validating the base-ISO section below). Mapping PP→CP imaging codes is **inference, not proof**: the CINE1-4 run (four consecutive PP entries) aligns with CP cases `0x18-0x1b`, which places SCHROME (just before CINE1) at CP case **`0x16` → `(record_idx 1, curve_code 4)`**, with STILL at `0xa` just before. The PP→imaging remap is code-based in `appFw.so` (no contiguous table found; `appFw` not yet disassembled), so the `0x16` link is strongly anchored but unconfirmed, and the concrete curve points at gamma record 1 remain unread. Confirming needs the appFw remap (AArch64 analysis) or an emulated CP read.

**Gamma generator `GetMainGamma` (`FUN_003cb8c8`), emulator-validated (observation).** The CP gamma code is the `PQD_Gamma` module. `GetMainGamma` selects a base curve from a static pointer table at VA `0xfce82c` (row `= *(int*)(desc+0x2c)` × `0x1c`, col `= *(byte*)(desc+0x34)` × 4), then *optionally* applies the `SabunGamma` (差分, differential) + contrast — but only when `desc[0x40]==1` or `desc[0x41]==1` **and** `desc[0x49]==0`. The base-curve table is far larger than first thought: **28 populated rows / 48 distinct curves** (not 8), each 129 × int32, output scale `0..0x20000` (17-bit). A Unicorn harness (`scratch emu/gamma_emu.py`, unicorn 2.1.4, maps the real image at `0x108000`, Thumb) **executes `GetMainGamma` on real firmware code** and reproduces the base curve bit-exact in the no-differential path — validating the mechanism against firmware data (same approach as the a1 emulator repo's §13 function-level AF harness).

**Per-look gamma is a pure base curve selected by a static table (observation + one inference).** The three descriptor builders feeding `GetMainGamma` (`FUN_009ca69a`/`…caca6`, `FUN_009caf26`, `FUN_009c993a`) set the base **row** from static in-image tables **`DAT_00cc0428`** / **`DAT_00cc02c0`** (8-byte stride, `idx→row`), and set `desc[0x49]=1` / leave the differential-enable short (`desc[0x40..0x41]`) at 0 — which forces `GetMainGamma`'s differential **off**, so the per-look output is a **direct copy of `base_table[row][col=6]`** (no runtime `SabunGamma`). The row table `DAT_00cc0428` (read firmware-exact) maps each gamma index to a row: `idx0→row0, 1→row8, 2→row0, 3→row1, 4→row8, 5→row4, 6→row5, 7→row6, …, 15→row37`. **Inference (coherence, not a hard trace):** the index is the **PP-gamma enum** — only under that binding does every look get a sensible distinct curve (`MOVIE0→row0, STILL1→row8, CINE1 3→row1, CINE2 4→row8, CINE3 5→row4, CINE4 6→row5, ITU709 7→row6, SLOG3 10→row3, STANDARD 15→row37`); the `record_idx` and CP-gamma-enum bindings produce collisions. Under it, **S-Cinetone (PP-gamma index 2) → base row 0 → curve at VA `0xcc07b4`** — the *same* standard "movie" gamma `MOVIE` uses, consistent with SCHROME having no special color matrix (its look is carried by the 3D LUT, not a unique tone curve). The index→row tables, the differential-off path, and the full 48-curve family are **proven/extracted**; the index=PP-enum binding (hence the row-0 conclusion) is the remaining inference — a hard confirmation needs appFw's gamma-command index mapping (AArch64 analysis) or a runtime RAM capture of the descriptor. Note: the earlier guess that `FUN_002fe218` builds this descriptor was **wrong** — that function builds a different, larger PQ struct (its `param_8[0x20]` is a packed bitfield, not the gamma row).

**Correction + full chain (observation; row index NOT statically resolved).** The `row0 = MOVIE` result above was wrong — it rested on an unverified `index = PP-gamma-enum` guess; retracted. What is now solid: (1) `GetMainGamma` *is* the real recording tone-curve stage — its error strings name `p_ContrastGamma`, `SabunGamma(DependFlag/Contrast/PicEff)`, and its I/O params are `MainGammaTableNum` + `GammaTable`/`GammaTableDualRec`/`GammaTableLvReflect`; the base table at `0xfce82c` (28 rows) holds genuine log (row28/31 col0, white≈0.65), HLG (rows 31–35) and SDR curves. (2) **appFw `set_picture_profile_i_gamma` (`FUN_02fefe58`) maps PP-gamma → `PP_GAMMA_TYPE`, read exactly:** MOVIE0→4, STILL1→5, **SCHROME(S-Cinetone)2→0x11**, CINE1 3→6, CINE2 4→7, CINE3 5→8, CINE4 6→9, ITU709 7→3, ITU709_800 8→0xb, SLOG2 9→0xa, SLOG3 10→0xc, HLG 11→0x10, HLG1-3→0xd/0xe/0xf. (3) **CP selector `FUN_002ee4e0` (`job_EC_CalcCaptureGamma`) read exactly:** switches on `develop[0x680]` (an "EC" enum, values `0,0xa,0x16,0x18-0x1d,0x1f,0x20-0x24`, *not* `PP_GAMMA_TYPE`) → `(record_idx, curve_code)`; case `0x16`, case `0xa`, and the **default** all give `(1, 4)`; `0x18→(4,0x20)…0x24→(0x11,0x64)`. **Two links remain open and both resist static hand-tracing:** (a) the `PP_GAMMA_TYPE(0x11) → EC-enum` remap (sits between appFw/av-cam and the CP selector, not located); (b) the `(record_idx/curve_code) → MainGammaTableNum (row)` step — every natural index value (record_idx, curve_code, PP_GAMMA_TYPE) fed into the `DAT_00cc0428`/`DAT_00cc02c0` row tables puts the S-Log looks on **SDR** rows, which is impossible, so either the row tables belong to the **GammaDispAssist** (monitor) path — strings `SET_GAMMA_DISP_ASSIST`, `SequenceAsync_SetGammaDispAssist` exist — and the recording `MainGammaTableNum` is set by a separate producer, or the index is a runtime-computed/struct-aliased value not reachable by static offset-tracing. Net: `GetMainGamma` + the full curve family are extracted and emulator-validated, and S-Cinetone's `PP_GAMMA_TYPE` is pinned (0x11), but the S-Cinetone → specific base row is **not** statically pinned; it needs the `MainGammaTableNum` producer traced or a runtime capture (the full-system a1 emulator does not model the CP core).

**Resolution — S-Cinetone recording gamma = base-curve row 39 (2026-12-18; supersedes the "not statically pinned" status above).** The prior blocker ("every natural index puts S-Log on SDR rows, impossible") is **resolved**: the row mapper is `FUN_009caf26` (`PQD_Gamma_Cetus2.cpp`, the leaf of the recording descriptor-builder chain `FUN_007a295e → thunk 0x9cf39c → FUN_009ca13c → FUN_009cac54 → FUN_009caf26`), and it diverts log/HLG looks through **later overrides** *after* the base-row table read, so their `DAT_00cc0428` entries never reach the output: `param_1[0x2c]==2 → row 0x1f (31)` (the S-Log3 curve, col0 white≈0.654), `param_1[0x18]!=0 → DAT_00cc04d8[...]` (the HLG table), `param_1[0xa]!=0 → row 0x2d (45)`. For an **SDR** look (no override fires) the row stays `base_row = DAT_00cc0428[idx]` (distinct-look path, `uVar12 = gammablock[0x10]`) or `DAT_00cc02c0[idx]` (default path, `uVar14 = gammablock[4]`). `DAT_00cc02c0` maps *every* index to row 0/10, so it cannot be the look selector; the distinct-look identity therefore rides the `DAT_00cc0428` index, and that index is **`PP_GAMMA_TYPE`** — the only binding under which every SDR gamma type gets a distinct, shape-appropriate curve (read firmware-exact): MOVIE `4→row8`, STILL `5→row4`, CINE1 `6→row5`, CINE2 `7→row6`, CINE3 `8→row7`, CINE4 `9→row8`, ITU709 `3→row1`, ITU709_800 `0xb→row8`, and **`DAT_00cc0428[0x0f..0x12] → rows 37,38,39,40`** — a contiguous "cine" group. **S-Cinetone `PP_GAMMA_TYPE 0x11 → row 39`** (dual-rec proxy row 43). Base-curve shapes (col0, 17-bit scale 0x20000): row 39 is full-white SDR with lifted mids (25%-in `0.163`, 50%-in `0.315`, 75%-in `0.809`) vs the standard row 0 (`0.121 / 0.234 / 0.728`) — the lifted-shadow, soft-highlight S-Cinetone signature. The exact 129-point row-39 curve (first points `0, 994, 1830, 2508, 3182, 3854, 4523, 5190 …` → `130944`) is **reproduced bit-exact by the Unicorn `GetMainGamma` harness** (`scratch emu/gamma_emu.py` with row=39,col=0). Status of each link: **proven/extracted** = the `FUN_009caf26` mapper, the `DAT_00cc0428`/`02c0`/`04c0`/`04d8`/`0570` row tables, the 48-curve base family, the row-39 curve, the emulator; **proven** = appFw `SCHROME→PP_GAMMA_TYPE 0x11`; **strong inference (coherence + elimination, not a single-instruction trace)** = that the CP's `DAT_00cc0428` index is `PP_GAMMA_TYPE` (hence S-Cinetone = row 39) — the un-traced step is the CP instruction assigning `PP_GAMMA_TYPE → gammablock[0x10]`, hidden behind the imaging job framework's buffer-relative dispatch (no resolved Ghidra xref to the globals). Note: this is the **recording** tone curve; the separate `GammaDispAssist` monitor path (`FUN_009caca6`, `PQD_Gamma_Cetus2.cpp`, sets its row from `DAT_00cc0428[param_1[4]*2]`) is a distinct consumer. The genuine ILCE-6700 v2.00 `cpapp-b.bin` (sha256 `61b7fe5c…`, from the official `BODYDATA.DAT` sha256 `d3c7db5b…` = the E9200 image, decrypted offline) is now extracted locally for cross-model corroboration / a future CP runtime capture.

**Matrix selection is deterministic (static).** In `CalColorParamSlctMov` (`0x22aeec`), the `switch(PP_COLOR_MODE)` case `0x17` (SCHROME) sets only the look byte `local_2c=1` and leaves the matrix selector at its initialised defaults **category `uStack_2a=4`, matrix-code `cStack_2b=0x15` (21)**. The secondary override `FUN_0022c038` is gated by `DAT_012a9be4&1` (default off), so in the normal path SCHROME's matrix is fixed `(cat 4, code 0x15)` — unlike the LUT slot, the matrix *selection* is not runtime-gated. The matrix fetch is `FUN_006aca4c(out, code, ctx)` (orchestrator `FUN_006a82f8` → selector, then `FUN_00229dc4` reads `output+1`=code and calls the fetch): `uVar2 = DAT_012abfe4[code]` (a remap byte table, clamp `>0x27→0`); matrix entry `= 0x12ac034 + uVar2*0x40` (`0x40`-byte entries); final `= base(FUN_006acb2a) + entry`, 3 rows at `+0/+0x10/+0x20`. **Both `0x12ac034` and `DAT_012abfe4` are above the CP image (`> ~0x1100d68`) — boot-assembled CP RAM, reformatted into `0x40`-byte entries**, not the 18-byte Q10 matrices found in the raw backup. So the matrix *selection* is static/deterministic (SCHROME → code `0x15`), but its concrete coefficients, like the LUT and gamma, resolve through a **boot-assembled catalog** (remap table + reformatted entries + a base matrix); extracting them needs the backup→RAM assembly mapping, not a direct backup-slot read. (An earlier guess that code `0x15` → backup `+0x1100` was disproved by this fetch code.)

### Boot-assembly mapping resolved — catalogs are backup-readable (observation)

The DRAM/CP-RAM catalogs are **not unreachable**: the registrar copies each backup record **verbatim** (memcpy) to a fixed RAM region whose base VA is listed statically in the region-pointer table at CP-image file offset `0xe699c0` (VA `0xf719c0`). Reading it (19 entries, `{region_VA, backup_id}`):

| record | region VA | role |
| :-- | :-- | :-- |
| `0x02a40000` | `0x12a9be4` | sparse coeff block |
| `0x02a40001` | `0x12aade4` | config + matrix catalog (`0x12ac034`) + remap (`0x12abfe4`) |
| `0x02a40002` | `0x150040c` | base-matrix source (`DAT_015004xx`) |
| `0x02a40003` | `0x150070c` | — |
| `0x02a40004..07` | `0x152fdb3 + k·0x500` | the 4 full-LUT slots |
| `0x02a40009/0b/0d/0e` | `0x12acde4 / 0x12ad1e4 / 0x12ad2e4 / 0x12b42e4` | — |

So any boot-assembled catalog VA maps to a backup file offset: `backup = record_data_start + (VA − region_base)`; record `0x02a40001` data starts at file `0x1b7620` (↔ VA `0x12aade4`). Applied to the matrix: `code 0x15 → DAT_012abfe4[0x15]=1 → catalog entry 1` at file `0x1b7620+0x1250+0x40 = 0x1b88b0`. That entry is a **delta over a base** (`FUN_006acb2a`, base from record `0x02a40002`) and does not normalise to Q10 1024 — i.e. the code-selected catalog is a secondary colour param; the main Q10 matrix is category-selected (SCHROME category `4`) through a different consumer. Net: the "boot-assembled ⇒ not statically reachable" boundary is **lifted** (every catalog is now backup-addressable).

**Conclusion — SCHROME has no look-specific colour-reproduction matrix.** Tracing the orchestrator `FUN_006a82f8`'s consumers (`FUN_006aca4c` = chroma curve/gain `0x40`-byte catalog; `FUN_006ab758` = AWB region math; `FUN_006ad0fe` = WB gain triple, writes 6 shorts with unity `0x100`) shows none is a per-look 3×3. And the selector case `0x17` leaves **both** category (`4`) and code (`0x15`) at their **defaults**, setting only the look byte — i.e. SCHROME reuses the shared default colour matrix. So the "S-Cinetone matrix" is not a distinct selectable entity; S-Cinetone's identity is the **3D LUT slot 1** (extracted, firmware-exact) plus the **SCHROME gamma curve** (the one look-specific piece still unread; now reachable via the backup→RAM mapping above). No per-look matrix coefficients are asserted, because none exists.

### S-Cinetone base-ISO shift (observation)

`appFw.so` defines model-difference minimum-ISO parameters bound to SCHROME gamma, each in still and movie variants:
- `PRM_HAITA_model_diff_iso_sensitivity_min_{still,movie}_in_gamma_schrome`
- `PRM_HAITA_model_diff_normal_iso_range_min_{still,movie}_in_gamma_schrome`
- picture-profile-scoped variants `..._setting_picture_profile_model_diff_{iso_sensitivity_min,normal_iso_range_min}_in_gamma_schrome` distinguishing `PP` (still) vs `PP_MOVIE`.

Each is an enum over `{NOT_SET, ISO_SENSITIVITY_100, _125, _320}`. So S-Cinetone raises the minimum/base ISO when its gamma is active (separately for the sensitivity floor and the normal-range floor, and separately for stills vs movie). The PRM/VAL strings appear only in parameter-system reflection tables (defn table `0x9c2960` 24-B entries `{name, type-ptr, 0x403}`; name arrays `0x4d1c678`, enum-member meta `0x9db608`); no `.text` code references them (full ADRP+ADD scan), so the parameter is resolved by numeric ID at runtime and the model's **selected floor (100/125/320) is not readable from this reflection metadata** — pinning it needs the HAITA parameter-value database (keyed by ID), not yet decoded. Mechanism + option set confirmed; exact value open.

Follow-up (strengthened negative): the defn table `0x9c2960` is one entry of a single **global reflection database** of 14,715 `{name-ptr, type-ptr, 0x403}` records spanning the whole firmware's enum names (`DFS_FACTOR_*` … `VAL_spinal_capture_mode_*`); it stores names and a type tag only, **no numeric values**. A prior full Ghidra analysis (`AppfwPP.java` over the a7RV/a1 appFw) reports `refFns=0` for every S-Cinetone/colormode signature string, matching the capstone scans (no code refs to PRM strings or table bases). So the SCHROME min-ISO value is resolved by data-driven code indexed numerically and is **not statically reachable by reference-following**; pinning the exact floor (100/125/320, still vs movie) would require emulation of the appFw parameter init, not static analysis. Value remains open; no fabricated figure recorded.

**Resolved — owner-verified from the camera (2026-12-18):** the S-Cinetone base-ISO floor is **125**, selecting the middle of the firmware's `{100, 125, 320}` option set. This is a hardware readout reported by the repo owner, not a static-analysis result; the still-vs-movie and sensitivity-floor-vs-normal-range granularity was not separately broken out (one value, 125). The static option set and the per-model (`PRM_HAITA_model_diff_*`) parameterization above are unchanged; only the selected floor is now pinned.

### Matrix re-verification — S-Cinetone color matrix = BT.709 base (code 0x15), triple-corroborated (2026-12-18)

A fresh Ghidra-headless decompile of `CalColorParamSlctMov` (`FUN_0022aeec`) confirms the selection contract exactly and positively identifies the matrix code, sharpening the earlier "reuses the shared default" wording. The selector initialises `category = 4`, `matrix-code (cStack_2b) = 0x15`, `look = 0xff`, then dispatches on `PP_COLOR_MODE = *(ctx+0x17)`:

- **`case 0x17` (SCHROME / S-Cinetone)** sets **only** the look byte (`local_2c = 1`) and jumps to the output tail; it never writes `category` or `matrix-code`, so they stay at the init defaults **`(category 4, code 0x15)`**. (The look byte `1` drives the 3D-LUT descriptor at output `+4`, which is runtime-bound — the slot-1 inference is unchanged.)

Code `0x15` is identified as S-Cinetone's / the BT.709 base matrix by **three independent static paths**:

1. **SCHROME color mode** (`case 0x17`) → leaves matrix code **`0x15`** (default).
2. **The "709" color mode** (`PP_COLOR_MODE 0x15`, appFw colormode `709`) → its case also falls through to the default, i.e. **code `0x15`** — so "709" and S-Cinetone share one matrix.
3. **The Cinematic-Vlog "S-Cinetone" Look** — the always-called cinematone override `FUN_0022c038` (gated by `DAT_012a9be4 & 1`) switches on `cinematone_mode = *(ctx+0x16c)`; **case 2 (the S-Cinetone Look) sets `matrix-code = 0x15`** (with `category 5`). Its sibling cases set distinct codes (Look 1 → `0x28`, 3 → `0x22`, 4 → `0x1f`, 5/6 → category `0x19`, codes `0x32`/`0x33`), so `0x15` is specific to the S-Cinetone Look, not a shared fallthrough.

The matrix fetch `FUN_006aca4c(out, code=0x15, ctx)` builds the result as `base(FUN_006acb2a, from record 0x02a40002 — an 8-byte per-row trim) + delta_entry(0x12ac034 + DAT_012abfe4[0x15]·0x40)`; `DAT_012abfe4[0x15] = 1` → catalog entry 1 (record `0x02a40001`, file `0x1b88b0`). This is a small delta over a BT.709-class base, not a strong primary rotation — consistent with Sony's published statement that "the base curve of S-Cinetone is BT.709". **Net (observation):** S-Cinetone has no bespoke primary matrix; its color-reproduction 3×3 is the BT.709 base (code `0x15`), shared with the 709 color mode and named by the Cinematic S-Cinetone Look. The look-distinctive color is the 3D LUT (slot 1), not the matrix — matching the white paper's "BT.709 base + film-tone essence".

### Picture-profile configuration — structure enumerated, scalar preset values runtime-gated (2026-12-18)

The full S-Cinetone Picture-Profile parameter set is present in `appFw.so` as a reflection family of 11 profiles (`setting_picture_profile0..10`), each carrying the standard PP controls: `gamma`, `colormode`, `black_level`, `black_gamma_{range,level}`, `knee_{mode,sensitivity,slope,point,max_point}`, `saturation`, `color_phase`, `color_depth_{r,g,b,c,m,y}` (six per-color channels), and `detail_{level,adjust_mode,adjust_vh_balance,adjust_bw_balance,adjust_limit,adjust_crispening,adjust_hilight_detail}`. S-Cinetone fixes `gamma = SCHROME` (base-curve row 39), `colormode = SCHROME` (BT.709 matrix code 0x15 + 3D-LUT slot 1), and raises the base-ISO floor (100/125/320, still vs movie). The remaining **scalar preset values** (black level, saturation, each color depth, color phase, knee, detail) are resolved at runtime from the HAITA parameter database **keyed by numeric ID** — the reflection tables hold names + type tags only (`refFns = 0`, no code references), so these values are **not statically reachable**; extracting them needs appFw parameter-init emulation or a runtime capture (same boundary as the base-ISO value).

## Resolved — the recording-gamma input domain is 16-bit linear with firmware-defined non-uniform abscissae (2026-12-18)

The S-Cinetone capture gamma (base-curve **row 39**, `PP_GAMMA_TYPE = 17`) is a 129-point tone curve produced by `GetMainGamma` (`FUN_003cb8c8`, VA `0x3cb8c8`). Its **input axis** — needed to port the curve to another platform or to resample it — was recovered by decompiling the `MakeGammaPointDataTable` body that runs inside `GetMainGamma` (it builds the error string `PQD: [Gamma] MakeGammaPointDataTable() MainGammaDivisionParam Error!` at VA `0xe2f4bf`). The firmware itself stores the per-point input positions as `MainGammaTableInput[0..128]` (debug-dump param descriptors at VA `0xe32546`+, four variants `<0>/<1>/<LV>/…` × 129 = 516 strings).

Contract (observation, from the decompiled loop writing `param_3 + 0x18 + i*4`):

- The input is a **16-bit value in `[0, 65535]`** (abscissae are clamped to `0xffff`).
- The axis is tiled by **12 octave-doubling segments**: widths `DAT_003cc018` = `{32,32,64,128,256,512,1024,2048,4096,8192,16384,32768}` at VA `0x3cc018`, starts `DAT_003cc030` = `{0,32,64,128,256,512,1024,2048,4096,8192,16384,32768}` at VA `0x3cc030` (each start = sum of prior widths; the 12 segments tile `[0,65536)`).
- Within segment `s`: step = `width[s] >> shift[s]`, point count = `width[s] / step = 2^shift[s]`, abscissae = `start[s] + k*step`. The **per-curve shift vector** is 12 bytes at `base_curve_ptr + 0x204` (the base-curve data structure extends past its 129 int32 values).
- Row 39 (and rows 0, 1) carry shifts `{0,0,1,2,3,4,5,4,3,4,4,3}` (Σ2^shift = 128 → 129 points). The resulting abscissae: `idx0 = 0`, uniform step 32 through `idx64 = 2048`, then coarsening to `idx128 = 65535`. (Row 31/S-Log3 carries a different, shadow-heavier shift vector `{5,4,4,4,3,3,3,3,3,2,2,2}`, Σ = 132, truncated at index 128.)

Octave-doubling segmentation is the canonical way to sample a **linear** signal with shadow-dense spacing, so the 16-bit input is sensor-**linear**, not an encoded/log signal. Independent confirmation: reconstructing row 31 (S-Log3) on its linear abscissae and comparing to the S-Log3 OETF matches in shape across mid/highlights (e.g. normalized output 0.213 vs 0.214 at idx 88, 0.654 vs 0.635 at idx 128); the only divergence is in deep shadow, where Sony has dropped S-Log3's 0.093 black pedestal (row 31 starts at ≈0) — a camera-tuned toe, not a different domain. Row 39 likewise starts at 0 (no pedestal).

Consequence: **row 39 is an exact function of 16-bit linear input**, with every sample abscissa known from the firmware. This is the same class of axis the BIONZ X EC-gamma stage uses (13-bit linear knots, see [E0505](0505-av-cam-cc-3dlut-and-ec-gamma-pipeline.md)), so porting row 39 to the a7R IVA EC-gamma is a well-defined linear→linear resample rather than a blind one. (The earlier concern that a uniform resample would misplace the tone is confirmed: the axis is strongly non-uniform/shadow-dense.)

## Resolved — the S-Cinetone color matrix is a7R IVA backup slot m=15 (code 0x15 / 709) (2026-12-18) — RETRACTED 2026-12-19

> **Retracted by [E2000003](2000003-bionz-xr-scinetone-16-axis-lmat.md).** The `0x15..0x1d → m = 15..23` mapping below has no code behind it: no CP code reads the 24-slot table (checked in the a7R V, ILCE-1 and ILCE-6700 CPs). The anchor was also wrong: S-Gamut3.Cine is code `0x1b` in the selector, and the a7R IVA PP8 `cc_out` holds `m = 22`. The BIONZ XR matrix is a 16-axis hue `Lmat`, and code `0x15` selects Lmat index 1 of record `0x02a4000d`. The text below is kept as written for the record.

The S-Cinetone color-reproduction matrix (`PP_COLOR_MODE 23` → matrix code `0x15`) is, on the ILCE-7RM4A, the 24-slot color-mode table entry **m = 15** (B-block slot 0): Q10 `[963, 86, -25, -31, 1133, -78, -24, -322, 1370]` (each row sums to 1024). The matrix is **byte-identical between the a7R V and a7R IVA** (shared 61 MP sensor); the ILCE-1 differs (different sensor), so the matrix must be read from the a7R V/IVA backup, not the a1 CP image used for the gamma/LUT work.

Slot identification (the table index is not the matrix code directly; the av-cam selector uses a TBB class map, see [E2667](2667-avcam-photographic-matrix-row-selector.md)): the CP selector's creative-look codes `0x15..0x1d` map linearly onto the B-block slots `m = 15..23`. The mapping is validated at its far end — code `0x1d` → `m = 23`, which is the S-Gamut3.Cine anchor `[1063, -5, -34, -55, 1048, 31, 0, -190, 1214]` (exact match in the extracted table). So code `0x15` → `m = 15`. Table in `CX88900_ALLLANG.bin` (a7R IVA backup, git-ignored, read-only): `T = 0x32e50`, modes 0–14 at `T+0x200+0x12·m`, modes 15–23 at `T+0x1100+0x12·(m-15)`; slot 23 at file `0x033fe0` matches the anchor, confirming the layout.

Note: these 24 slots are **working-space color-reproduction matrices** (row-sum 1024), not sensor→primary gamut conversions, so identifying the 709 slot by matching a computed `M_SG3C→709 · B8` fails (wrong model) — the code→slot mapping is the correct route. The matrix is gentle (diagonal 963/1133/1370, slight desaturation), matching S-Cinetone's natural color; the earlier analytical fit's matrix (diagonal ≈ 1739) was oversaturated. The look rotation lives in the 3D LUT (slot 1), not the matrix.

### Complete firmware-exact S-Cinetone preset (for the a7R IVA)

All three components were assembled (the matrix entry is superseded, see below; gamma and LUT unchanged) (host-side, not committed; delivered outside the frozen `mods/` tree):

- **Gamma:** base-curve row 39 resampled to the a7R IVA EC-gamma record-31 knot grid via an S-Log3 reflectance bridge (`k = 5.02e-5` from the a1's own S-Log3 row 31), 96 × uint16, white `0xFFC0`, 75 active knots then firmware hard-clip to white (reflectance ≈ 1.7). 16-bit precision (64× finer than the prior 10-bit fit).
- **Matrix (superseded 2026-12-19):** single-matrix Lmat approximation `color_q10 = [1023, -94, 95, -37, 1121, -60, 120, -122, 1026]` ([E2000003](2000003-bionz-xr-scinetone-16-axis-lmat.md) §5; derived model, not firmware-exact). Retracted original: `[963, 86, -25, -31, 1133, -78, -24, -322, 1370]` (slot m=15).
- **3D LUT:** backup record `0x02a40005` (slot 1), 5×9×9 YCbCr signed-byte deltas, packed to the 1215-byte `refadr` format (3 planar 405-byte planes), 520 non-zero deltas.

## Resolved — the a7R IVA picture-profile state is a PP on/off flag, not a slot index (2026-12-18)

To bind the ported look to a picture profile, the question is whether the imaging pipeline exposes *which* of PP1–PP10 is selected. It does not. The a7R IVA PP state was read from the real `sony-a7rm4a` `pmemsave` dumps captured in [E0894](0894-ilce-7rm4a-113-filmsimulations-target-profile.md) (git-ignored, `artifacts/qemu-work/a7rm4a/runs-e0893/`; `pp_off.bin` vs `pp_8.bin`, span `0x035C6000`..`0x051C6000`, 28 MiB each — a PP-Off-vs-PP8 pair).

Observation (byte diff of the two dumps):

| PA | field | PP Off → PP8 |
| --- | --- | --- |
| `0x044E1E10` | `pp_mode` | `0 → 1` |
| `0x044E1E14` | `pp_color_mode` | `0 → 11` (S-Gamut3.Cine) |
| `0x044E1E35` | `pp_gamma_type` | `0 → 12` (S-Log3) |
| `0x044E1E3D` | (tuning) | `0 → 5` |
| `0x044E1E3F` | (tuning) | `0 → 249` |

The decisive facts: `pp_mode` goes to **1**, not 8 — it is an **on/off** flag, not the slot number. The whole PP-state block holds only the **resolved** parameters the pipeline consumes (`pp_color_mode`, `pp_gamma_type`), never the PP1–PP10 index: across the entire 28 MiB diff only 26 scattered bytes take the value 8, none inside any PP structure (image/counter noise). The firmware resolves the PP selection into colour-mode + gamma **upstream** and discards the slot index before the CC stage.

Consequence (contract): a strict per-slot gate (apply for PP1 only, not PP2–PP10) is **not available imaging-side** on the a7R IVA — the only PP signal a CC-stage hook can read is "a profile is active" (`pp_mode != 0`) plus the resolved colour-mode/gamma. This matches how the shipped looks key off a profile ([E0894](0894-ilce-7rm4a-113-filmsimulations-target-profile.md) `movie_pp8_embedded` gates on the S-Log3 / S-Gamut3.Cine signature, not a slot). Resolving an actual slot index would require a PP1 QEMU capture and, given the block carries no index byte, would very likely still show none.

## PP-gate contract and gated colour-mod packaging — build + Unicorn only, no camera (2026-12-18)

The ported S-Cinetone preset is delivered on the a7R IVA through the existing generic CC/EC replacement engine (`liro_cc`, target `a7rm4a_113`; vtable/EC-dir addresses as in [E0894](0894-ilce-7rm4a-113-filmsimulations-target-profile.md)), packaged as an SMOD v2 lifecycle mod that installs over the proven USB-chunk Mod Loader v2 route and reverts on battery pull ([E0900](0900-ilce-7rm4a-113-physical-run-probe-ok-card-read-eio.md)–[E0904](0904-ilce-7rm4a-113-filmsimulations-on-hardware.md)). Gating it to a picture profile added one firmware read to the resident hook.

Gate contract (observation of the implemented engine change; the engine/mod source and binary are downstream artifacts, not committed here):

- The resident CC hook reads a one-byte flag each frame at `pp_mode` VA `0x644E1E10` (= `0x60000000 + PA 0x044E1E10`, the engine's `FW_BASE + PA` convention). It applies the S-Cinetone bank only while that byte is non-zero (any Picture Profile active) and otherwise takes the engine's bypass path, which restores the stock matrix/LUT over the normal restore window and un-redirects the EC-gamma directory — so the look follows the camera's PP switch and PP Off passes stock through.
- The gate pointer is carried in a field appended to the **end** of the engine's shared-memory ABI (offset `0x1510`, after `stock_slots`). This placement is required: the hand-written vtable trampoline hardcodes `orig_cap_fn` at SHM `+0x30` and `orig_live_fn` at `+0x4c` immediately after the 28-byte descriptor, so growing the descriptor would corrupt those offsets; appending at the struct end leaves every existing offset (descriptor, `orig_*`, `banks` at `+0x1b8`) unchanged. A zero pointer means "no gate" (always active), preserving the engine's prior behaviour for other targets.

Verification (host-side; no camera):

- Build is position-independent and NEON-free: the gated resident blob is 1332 bytes (was 1300; the thunk layout is unchanged — `CAP_THUNK0_OFF = 0x54`, `LIVE_THUNK0_OFF = 0x8c`, stride 8), and the packed SMOD v2 mod has **0 absolute relocations** (SHA-256 `d49e4a58e0197cbc8726a134c021636d05de9d899293b093582077dc8fe4e6ac`, host artifact, not committed).
- Unicorn (real gated `bionz_cc_post` against emulated firmware RAM): gate **open** (`pp_mode=1`) applies the bank; gate **closed** (`pp_mode=0`) leaves stock untouched; the **on→off transition** restores the stock matrix and un-redirects the EC directory; gate **absent** (zero pointer) stays always-active (backward compatible). The mod's own install/uninstall lifecycle test confirms ON writes the SHM header/bank/`pp_gate_va = 0x644E1E10` and patches the vtables into the installed code, and OFF restores vtables + EC directory and zeroes the SHM magic.

Status: **build + Unicorn only; not run on a physical ILCE-7RM4A.** The gate reads one byte per CC frame; its real-hardware effect is unverified. The engine, the mod source, and the compiled mod are downstream deliverables (they belong to `AlphaPrism-dev/prism-mods` and the USB launcher case in `AlphaPrism-dev/prism-loader`), not to this research repository.

## Boundaries

Host tooling only: Ghidra headless on a read-only, git-ignored CP image, an offline read-only Python byte scan of read-only, git-ignored factory backups (a7R V `CX89200_ALLLANG.bin` and a7R IVA `CX88900_ALLLANG.bin`), and a read-only byte diff of the git-ignored a7R IVA QEMU `pmemsave` dumps from [E0894](0894-ilce-7rm4a-113-filmsimulations-target-profile.md). No camera, USB, SD, or `/dev/mem` access. No firmware, raw dumps, or decompiled C is committed — only addresses, the register/struct layout, matrix/LUT coefficient values that are camera-tuning constants (not copyrightable code), and the plain-English selection and gate contracts. The firmware-exact bank payload (verbatim-derived LUT bytes in particular) and the compiled mod binary are **not** committed in any repository; they are built as release assets outside git, per `AlphaPrism-dev/prism-mods` policy.
