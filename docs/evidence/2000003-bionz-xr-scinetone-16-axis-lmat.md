# E2000003 — BIONZ XR S-Cinetone color matrix is a 16-axis hue linear matrix (Lmat), not backup slot m=15

- **ID:** E2000003
- **Date:** 2026-12-19
- **Claim:** On the ILCE-7RM5 (a7R V, BIONZ XR), the colour-reproduction matrix is not one 3×3 per colour mode. The CP builds sixteen Q10 3×3 matrices per frame, one per hue axis (the firmware's own log strings call it `Lmat`), from six colour-difference coefficients per axis held in factory-backup record `0x02a4000d`. There are three coefficient sets per matrix index, blended by the auto white balance (AWB) light-source weights. S-Cinetone's selector code `0x15` maps to Lmat index 1. The 24-slot 18-byte matrix table in record `0x02a40001`, including slot `m = 15`, is not read by the a7R V CP. So the "S-Cinetone matrix = slot m=15" result of [E2000001](2000001-cp-scinetone-color-param-selector-and-dram-catalog.md) and [E2000002](2000002-scinetone-firmware-exact-definition-and-a7riva-port.md) is **retracted**. For BIONZ X bodies, which take one 3×3 per colour mode, a single-matrix approximation is derived (§5).
- **Status:** Lmat mechanism, layout and the `code 0x15 → index 1` mapping = **verified-offline** (static decompilation of the a7R V CP). m=15 refutation = **verified-offline** (no code path reads the table, checked in the a7R V, ILCE-1 and ILCE-6700 CPs). Single-matrix approximation = **derived model**, not firmware-exact. Not executed on hardware or in an emulator. No camera, USB, SD or `/dev/mem` access.
- **Firmware hash / artifact configuration** (local, git-ignored, read-only; never committed):
  - a7R V firmware update `BODYDATA.DAT`, `754,525,608 B`, SHA-256 `51e1176a255a9a4b4782dfbcfa6c5f332b71173bdfe9ed2bcf4fca6bcbc6c2e2`, unpacked with the BIONZ XR `fwtool`.
  - a7R V CP image `cpapp-b.bin` (`nflasha8`), `17,617,008 B`, SHA-256 `3269bf62426339791fcfbe8529698cd4accbe6c3d2ea61cd7c368a90ab7ee7c8`. Ghidra 12.2 headless, `ARM:LE:32:v8T`, Thumb forced, base **VA = file offset + 0x108000**, switch/aggressive-instruction/parameter-ID analyzers off.
  - a7R V factory backup `CX89200_ALLLANG.bin`, `2,372,469 B`, SHA-256 `a3b036d3e1dbeeb7c6e2fc7f02d41e5fc2731b8ba8165c3ee9927d9b504a876c` (same file as in E2000001/E2000002). Record `0x02a4000d` is byte-identical in all 12 regional `CX89200_*` / `CX89201_*` backups of the package.
  - Cross-checks: ILCE-1 `cpapp-b.bin` SHA-256 `5c8528f4…` (E2000002); ILCE-6700 2.00 `cpapp-b.bin` SHA-256 `61b7fe5c…`; a7R IVA backup `CX88900_ALLLANG.bin` SHA-256 `f3aa02b6…`.
- **Source:** static disassembly (Ghidra headless, capstone) and offline read-only Python scans; host tooling only. Builds on [E2000001](2000001-cp-scinetone-color-param-selector-and-dram-catalog.md), [E2000002](2000002-scinetone-firmware-exact-definition-and-a7riva-port.md), [E0894](0894-ilce-7rm4a-113-filmsimulations-target-profile.md).

## 1. Slot m=15 is not S-Cinetone's matrix (observation)

- No code in the a7R V CP builds the address of, indexes into, or holds a data pointer to the 24-slot table in record `0x02a40001` (`+0x200..+0x3a0` A-block, `+0x1100..+0x11b0` B-block). The record maps to RAM `0x16b0f14` (region table at CP file `0xc073c0`, entries `{id, VA, size}`). Checks: a register-tracked scan of all 141 base-use sites, a scan for ×18 index arithmetic, and a search of every aligned u32 in the image for pointers into either block. All are empty; the only reads in the span are scalar `ldrb`/`ldrh` of configuration bytes.
- The same holds in the ILCE-1 CP (85 sites, record at `0x12aade4`) and the ILCE-6700 CP (103 sites, record at `0x16f1094`).
- The `0x15..0x1d → m = 15..23` mapping in E2000001/E2000002 had no code behind it, and its anchor was wrong. In the ILCE-1 selector, S-Gamut3.Cine gives code `0x1b`, not `0x1d`. The physically read a7R IVA PP8 (S-Gamut3.Cine) `cc_out` holds B slot 7 (`m = 22`), not `m = 23` ([E0894](0894-ilce-7rm4a-113-filmsimulations-target-profile.md)).
- A search of the whole a7R V package (backup, CP image, `cpImg.dat`, AP files) for any other 3×3 with equal row sums, as int16, int32 or float32, finds only the known 24 + 6 rows. The CP image hits were instruction bytes.
- Code `0x15` also feeds an AWB stage. The a7R V routine `0x71e670` (ILCE-1 `0x6aca4c`) uses it to pick a 3×8 row block from record `0x02a40001 +0x1250` via the remap at `+0x1200`. Its consumer `FUN_00231eb8` (ILCE-1 `FUN_00229dc4`) is AWB: eight gains, temporally smoothed and clamped per frame.

## 2. The Lmat builder (observation)

All addresses are a7R V CP VAs.

- **Builder `FUN_0071d37c`.** Runs once per frame and loops `k = 0..15`. For each axis it builds a Q10 3×3 (identity `1024`) and stores it by `FUN_0071ecf2` at colour-output `+0x5c + 0x12·k`. After the loop, entry 0 is also copied to output `+0xc2`.
- **Choice of source**, by the colour code byte at colour-state `+0x25`. The selector `CalColorParamSlctMov` writes category to `+0x24` and code to `+0x25` (stores at `0x233c50`/`0x233c54`).
  - Codes `0x10, 0x11, 0x24, 0x25`: computed from a colour temperature (`FUN_0071e544`, 13 breakpoints at record `+0x6660` in units of mired × 1024).
  - Code `0x35`: the constant identity at `0xcb2668`.
  - All other codes: loaded by `FUN_0071e41e`.
- **Loader `FUN_0071e41e(out, k, ctx, code)`.**
  - Index: `idx = rec0d[0x196 + code]` for `code ≤ 0x33`, else 0; `idx > 0x37` becomes 0.
  - For each illuminant set `t = 0..2`, it reads six int16 coefficients `(a, b, c, d, e, f)`:
    - `idx < 0x20`: at `rec0d + 0x1e0 + idx·0x300 + t·0xc0 + k·0xc` (`k ≤ 15`);
    - `idx ≥ 0x20`: at `rec0d + 0x61e0 + (idx − 0x20)·0x30 + t·0xc` (no per-axis variation).
  - Each set expands to
    ```
    [ D_R + a + b   −a            −b          ]
    [ −c            D_G + c + d   −d          ]
    [ −e            −f            D_B + e + f ]
    ```
    so each row sums to its diagonal base. `D_R, D_G, D_B` come from colour-state `+0x1a0/+0x1a2/+0x1a4`.
- **Illuminant blend.** AWB supplies five weights out of 256 at colour-state `+0x76..+0x7e`, rate-limited per frame.
  - `L70 = M0 + w76·(M1 − M0)`.
  - `L88` is `M0`, `M1` or `M2` when the matching weight is 256; otherwise `M0 + w7a·(M2 − M0) + w7c·(M1 − M0)`.
  - Result: `L88·w7e + L70·(1 − w7e)`.
  - With all weights zero the result is `M0`, so set 0 is the base set.
- **Axis setup `FUN_00234344`.**
  - Axis positions: 16 u16 values at `rec0d + 0x100` on a `0..1023` hue circle (360°). The a7R V values are `0, 64, …, 960`, i.e. every 22.5°.
  - Mixing shift: `rec0d + 0x120`, value 1.
  - Inverse axis spacings are written as mixing gains.
  - Error strings `CC: Lmat Axis Error` and `CC: Lmat coef mix gain Error` name the block.
- **Record.** `0x02a4000d` is `0x7000 B` at RAM `0x16b3414`. In the BK4 container of `CX89200_ALLLANG.bin` its 6-byte descriptor is at file `0x11c99a` and its data at file `0x1bbd50`.
- **Where the old searches went wrong.** The stored values are six colour-difference coefficients per axis, not 3×3 rows, so all earlier searches for stored row-sum-1024 matrices missed them.

## 3. S-Cinetone → Lmat index 1 (observation + carried selection)

- The remap gives `rec0d[0x196 + 0x15] = 1`. Only codes `0x0a` and `0x15` use index 1.
- The S-Cinetone selection itself (SCHROME leaves code `0x15` at its default) comes from the ILCE-1 selector in E2000001. The a7R V selector has the same structure (code stored at `+0x25`; immediate `0x15` and `0x17` loads at `0x233d42` and `0x233cd2`), but its SCHROME case was not re-decompiled.
- With `D = 1024`, Lmat index 1, set 0, axis 0 is Q10 `[1001, −110, 133 / −126, 1197, −47 / 112, −115, 1027]`. Diagonals across the 16 axes range from 914 to 1245, the same magnitude as the BIONZ X colour-mode slots.
- The 48 per-axis matrices are factory tuning data and are not reproduced here. Only the layout and the derived approximation of §5 are committed.

## 4. Related stages (observation)

- **3D LUT.** `FUN_00231654` (log `CC: Create3DLUT … Level:%d ConvSD:%d`) builds the colour-mode 3D LUT from a planar signed-byte delta grid (planes 405 B apart, the record `0x02a40005` format of E2000002), scaled by a level byte `>> 3`. It uses the Q14 colour-difference constants `0xd17/0x6eb/0x3f45/−0x71e` and runs on top of Lmat. The slot-1 inference of E2000002 is unchanged.
- **Not the recording matrix:**
  - `MLUT` matrices (named presets `MLUT_MTX_A_REG_SG3CTOBT709`, `…SG3TOBT709`, `…SG3CTOSG3`, `MLUT_MTX_C_REG_FULLTOLEGAL`) belong to the S-Log3-input monitoring/LUT looks (`SL3SG3C_TO_S709`, `…709800`, user LUT, Cine EI).
  - `RawColorMatrix` (log `FW: RawColorMatrix[%d]…`) is AP-supplied clip metadata for RAW output.
  - The 9-field `SET_RGB_MATRIX` / `ss_RGBMatrix*` + `RGBMatrixSW` is the cinema-line paint matrix (appFw User/Multi Matrix).
- **Ranking used to find the builder.** A Ghidra pass ranked all CP functions by multiply count, Q10/Q12/Q14 shifts and `ldrsh` use. The builder came out of that list.

## 5. Single-matrix approximation for BIONZ X (derived model)

- **The constraint.** The a7R IVA (BIONZ X) applies one Q10 3×3 per colour mode and has no Lmat (its backup carries no `0x02a4000d` data). A port therefore needs one 3×3.
- **Choice and result.** With the base set (`t = 0`), Lmat index 1 and `D = 1024`, the axis mean is Q10 **`[1023, −94, 95, −37, 1121, −60, 120, −122, 1026]`** (rows sum to 1024). Stored in [`data/2000003-scinetone-lmat-approx.json`](data/2000003-scinetone-lmat-approx.json).
- **Test method.** The firmware's hue convention (which colour is axis 0, and in which direction hue runs) was not traced. So a chroma-weighted least-squares single-matrix fit was run for all 32 conventions (16 rotations × 2 directions). The test set was 20,000 random linear RGB triples, hue from the BT.709 Cb/Cr angle, linear interpolation between adjacent axes.
- **Results:**
  - The average of the 32 fits equals the axis mean to 0.1 Q10, so the axis mean is the convention-free choice.
  - Individual conventions differ by about ±11–25 Q10 (std) per coefficient.
  - Any single 3×3 leaves 2.1–3.3 % RMS (linear 0–1) of hue-selective error.
- **Comparison.**
  - The approximation is milder than every a7R IVA slot; the nearest is `m = 4` at about 65 Q10 RMS.
  - Set 1 and set 2 axis means are `[1122, −112, 14 / 51, 1059, −86 / 98, −140, 1066]` and `[1174, −151, 1 / −123, 1191, −44 / 7, −49, 1066]`, for scenes AWB classifies under the other light sources.
- **Inference.** Lmat and the BIONZ X slot matrices are both white-preserving working-space matrices of the same magnitude, applied after each body's own sensor pre-stage. Treating Lmat as the counterpart of the slot matrix is therefore reasonable, but not proven: the a7R V pre-stage (sensor → working space) was not located.

## 6. Open

- Writer and value of the diagonal base `D` (colour-state `+0x1a0..+0x1a4`). Traced 2026-12-19, still open. A decompile-and-grep of all 16,042 functions in `0x200000..0x780000` found no halfword store to these state fields; they are probably filled by a bulk copy. Two firmware facts support `D = 1024`:
  - The sister per-axis builder `FUN_0071e206` uses the same `[D+a+b, −a, −b]` layout with `D` hard-coded to `0x4000` (the Q14 identity).
  - In one mode branch, `FUN_0071d37c` renormalises each row to sum to `0x400`. In this layout the row sum equals `D`.
  - The output struct's `+0x1a0..` (written by `FUN_00234344`: axes at `+0x1a0`, mix gains at `+0x1c0`, shift at `+0x1e0`) is a different struct (`out[2]`, not `ctx[1]`).
- The hue convention and mixing formula (`FUN_00234344` gains, shift 1) for an exact per-pixel Lmat port. Traced 2026-12-19, not resolvable from the firmware alone:
  - The ISP computes the hue angle; the CP only programs the axes (`rec0d+0x100`, evenly spaced).
  - No axis names are present in the a7R V or ILCE-6700 images. The 16 per-axis user hue/sat controls (`cfg+0xd8`, `cfg+0x118`, applied in `FUN_0071c0aa`) match the layout of Sony's broadcast "Multi Matrix". Its public area order (B, B+, MG−, …, B−) is an outside lead only.
  - A data test is non-discriminating. Scoring each convention by the hue rotation each axis matrix applies to colours at its own hue gives a flat 5.8–7.6° RMS profile with 180° symmetry, and the best offset varies between Lmat indices.
  - The single-matrix approximation is the axis mean, so it is independent of the convention.
- The a7R V SCHROME case, re-decompiled directly rather than carried over from the ILCE-1.
- The sensor → working-space pre-stage.

## Boundaries

Host tooling only: Ghidra headless and capstone on read-only, git-ignored CP images, and offline read-only Python scans of read-only, git-ignored factory backups. No camera, USB, SD or `/dev/mem` access, and nothing executed on hardware or in an emulator. Not committed: firmware, raw dumps, decompiled C, the 48 per-axis Lmat matrices and the 3D-LUT bytes. Committed: addresses, the record layout, the selection contract, one example matrix, and a derived approximation that contains no firmware bytes.
