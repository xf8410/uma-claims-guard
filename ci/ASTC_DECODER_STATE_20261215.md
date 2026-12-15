# ASTC CPU 解码现状复核（2026-12-15 最新 main）

对应 claim：`astc-decoder-code-state`（verified → superseded）。

旧描述（单分区颜色线性近似、权重最近网格点、多分区 return null 落灰）与最新 main 源码不符；
按源码与 CI 复核如下，新 claim 为 `astc-decoder-code-state-20261215`。

## 源码提交（原始 git log）

```sh
cd uma-offline
git log --format="%h %ci %s" -- engine/src/format/astc/AstcBlock.kt engine/src/format/astc/AstcDecoder.kt | head -14
```

```
e345ad1 2026-12-15 05:48:12 +0800 fix(astc): void-extent U16 to UNORM8 uses high byte, not rounded
ffd4a2c 2026-12-15 05:35:48 +0800 fix(astc): reject HDR void-extent in LDR profile; test HDR endpoint modes
f29e6b0 2026-12-15 05:31:27 +0800 feat(astc): validate void-extent reserved bits and extent coordinates; add tests
b2924a7 2026-12-15 05:28:18 +0800 fix(astc): fill gray for truncated blocks in decode() path
8b597df 2026-12-15 03:45:40 +0800 perf(astc): allocation-free endpoint unpack into reusable scratch
e6a1040 2026-12-15 03:38:21 +0800 perf(astc): reuse scratch buffers across blocks in decode/decodeScaled
257ba75 2026-12-15 03:31:27 +0800 fix(astc): handle 4-component void-extent color in decodeScaled
1be2a58 2026-12-15 03:28:21 +0800 feat(astc): streaming box-downsample decode, scaled LRU cache, upload cap at 2048px
c42879d 2026-12-15 02:55:05 +0800 feat(astc): support multi-partition blocks (2/3/4) with procedural partition tables and real-vector tests
6a239b9 2026-12-15 02:29:50 +0800 feat(engine): complete ASTC single-partition LDR decode (endpoints, weights, tables, real vectors)
b4ac972 2026-12-14 14:23:37 +0800 astc: route non-void blocks through AstcBlock decode; stats now constant/single/other
ab64cae 2026-12-14 14:23:26 +0800 astc: weight dequant tables + single-partition block decode (mode/weights/endpoints/lerp)
9a4eaac 2026-12-14 08:39:22 +0800 astc: CPU decoder stage 1 — void-extent constant blocks (transparent UI backgrounds)
```

## 现状（按源码）

- `AstcBlock.kt`：块模式 → 权重 ISE（字节倒序 + 位反序）→ 分区 1/2/3/4 与 CEM 解码 →
  颜色端点 ISE 与 `ColorUnquantTables` 反量化 → `ColorEndpoints.unpackInto` →
  `PartitionTable.selectPartition` 过程化分区图样 → 双平面第二权重平面 →
  `infillWeights` 截断精度双线性填充 → 逐像素插值。
- `AstcDecoder.kt`：void-extent 校验 reserved/extent（HDR void 拒绝并输出洋红）；
  单/多分区统一走 `AstcBlock.decodeInto`；非法/截断块灰填充并计入 `lastStats[2]`；
  `decodeScaled` 流式盒式降采样。
- 单测：`engine/src/test/kotlin/Astc*` 共 24 个文件 / 138 个 `@Test`，含真实语料 golden
  （`AstcFullFileGoldenTest`、`AstcMultiPartitionTest`、`AstcDualPlaneMultiTest`、
  `AstcLargeImageGoldenTest`、`AstcLargeMixedScaledTest`、`AstcBnr012GoldenTest`、
  `AstcLuminanceDeltaTest` 等，期望值取自独立 WASM 参考解码器逐像素输出）与合成块
  （`AstcBlockSize8x8Test`、`AstcInvalidBlockTest`、`AstcBlockModeTest` 等）。
- CI：uma-offline engine-test run #125（head c75728a9）success；claims-guard 同 head success。
- 局限：HDR CEM（1/2/3/7/11/14/15）未覆盖；真实语料块尺寸只有 4×4 / 6×6。

## 结论

旧 claim 被最新 main 源码证伪，以 `astc-decoder-code-state-20261215` 取代；
ASTC CPU 解码仍只作兜底/离线转码，不改变 `astc-cpu-decoder-not-primary-route` 决策。
