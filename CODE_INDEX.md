# 代码索引

本仓代码只有守门脚本；引擎与工具源码在 xf8410/uma-offline（公开），
结论源文档在 xf8410/uma-research（公开）。完成度以 CLAIMS.json 的 claim 状态为准，
下表跨仓文件只给入口，状态回指 claim id。

## 本仓守门代码（行数由 gen_index.mjs 生成，claims-guard 校验）

<!-- BEGIN GENERATED:code-index -->
| path | lines |
|---|---:|
| scripts/claims-guard.mjs | 410 |
| scripts/gen_index.mjs | 71 |
| scripts/guard-selftest.mjs | 104 |
| .github/workflows/claims-guard.yml | 34 |
<!-- END GENERATED:code-index -->

## 跨仓入口（uma-offline）

| 内容 | 文件 | 对应 claim |
|---|---|---|
| iOS 下载源（BASE 写死 iOS 路径） | [`tools/dl_all.mjs`](https://github.com/xf8410/uma-offline/blob/main/tools/dl_all.mjs) | `local-packs-are-ios` |
| ASTC 设备限制测试记录所在 Activity | [`engine/src/main/java/com/umameta/engine/MainActivity.kt`](https://github.com/xf8410/uma-offline/blob/main/engine/src/main/java/com/umameta/engine/MainActivity.kt) | `astc-device-6x6` |
| ASTC 单分区组装（近似实现） | [`engine/src/format/astc/AstcBlock.kt`](https://github.com/xf8410/uma-offline/blob/main/engine/src/format/astc/AstcBlock.kt) | `astc-decoder-code-state` |
| ASTC 解码器接线 | [`engine/src/format/astc/AstcDecoder.kt`](https://github.com/xf8410/uma-offline/blob/main/engine/src/format/astc/AstcDecoder.kt) | `astc-decoder-code-state` |
| TrainingSystem（覆盖事件恢复后） | [`engine/src/game/TrainingSystem.kt`](https://github.com/xf8410/uma-offline/blob/main/engine/src/game/TrainingSystem.kt) | `trainingsystem-overwrite-incident` |
| CriMask | [`engine/src/format/CriMask.kt`](https://github.com/xf8410/uma-offline/blob/main/engine/src/format/CriMask.kt) | `cri-mask-32-32` |
| USM MPEG-1 组帧 | [`tools/usm_mpeg1.js`](https://github.com/xf8410/uma-offline/blob/main/tools/usm_mpeg1.js) | `usm-mpeg1-framing-600-659` |
| 安卓 assetbundle 抽样验证（platform/Texture2D 枚举） | [`ci/android/verify_samples.mjs`](https://github.com/xf8410/uma-offline/blob/main/ci/android/verify_samples.mjs) | `android-branch-texture-format` |

## 本仓文档入口

- 交接原文：[ci/HANDOFF.md](ci/HANDOFF.md)
- 设备实测记录：[ci/ASTC_DEVICE_LIMIT.md](ci/ASTC_DEVICE_LIMIT.md)
- 旧 ASTC 路线计划（已被取代为兜底）：[ci/ASTC_CPU_DECODER_PLAN.md](ci/ASTC_CPU_DECODER_PLAN.md)
- 本轮复验报告：[ci/REVERIFY_20261214.md](ci/REVERIFY_20261214.md)
