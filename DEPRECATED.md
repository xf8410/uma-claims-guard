# 淘汰与作废清单

> 只列**结论已被推翻或已被取代**的条目。第一列为机读 token：claim id 或文件名，
> claims-guard 会校验 verified 结论不得引用已淘汰条目、INDEX 不得登记已淘汰文档。

| 文档/claim | 状态 | 原因 | 现行权威 |
|---|---|---|---|
| `android-resources-downloaded` | 已取代 | 旧误说「安卓资源已下载」；实测 packs/android 只有 master/movie 两清单 | `android-packs-only-master-movie`（CLAIMS.json） |
| `astc-cpu-decoder-is-primary-route` | 已取代 | 旧路线以 ASTC CPU 解码为主路线；运行时成本与 1:1 口径冲突，降为兜底 | `astc-cpu-decoder-not-primary-route`（CLAIMS.json） |
| `gpu-direct-upload-ios-6x6` | 已推翻 | 假设官方 iOS 6x6 可 GPU 直传；实测 err=0x501（单次实验，已降级待复核） | `astc-6x6-upload-single-observation`（CLAIMS.json） |
| `astc-device-6x6` | 已取代 | 单次实验现象（0x501，无原始 logcat）被过度概括为「本机只支持 ASTC 4×4」，降级待复核 | `astc-6x6-upload-single-observation`（CLAIMS.json） |
| `astc-decoder-code-state` | 已取代 | 旧源码状态（单分区近似/多分区落灰）已被最新 main 实现覆盖 | `astc-decoder-code-state-20261215`（CLAIMS.json） |
| `USM_ENCRYPTION.md` | 作废 | 早期认为 USM 视频被加密；495 全量普查后视频为明文（详见 uma-research） | `01_DECRYPT.md` |
| `USM_CODEC_TRUTH.md` | 取代 | 编码统计被全量普查修正 | `01_DECRYPT.md` |
| `frontend/*.html` | 错误方向 | HTML/WebView 自建大厅方向（详见 uma-research 07 篇） | `07_UI_WRONG_DIRECTION.md` |

## 判定为「现行有效」的关键结论

以 CLAIMS.json status=verified 为准；reported/inferred/open 不得当作实测引用。
本仓 `migration` 说明：结论源仓为 xf8410/uma-research（01-07 合并文档），
代码源仓为 xf8410/uma-offline。
