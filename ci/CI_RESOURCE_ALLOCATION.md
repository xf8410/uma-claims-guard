# 安卓资源重下：CI 分配表（2026-12-14）

> 前提（已实测，见 REVERIFY 与 CLAIMS `local-packs-are-ios`）：本机 packs/full、packs/2d 全是 iOS 包
> （platform=9；对照官方 APK 为 13）。重下的目标是安卓 CDN 包，验证通过前不全量下载。
> 清单规模为 iOS manifest.jsonl 盘点（334117 文件 / 15.4 GiB）的代理值，安卓以其 manifest 实测为准。

## 原则

1. 执行 workflow 放在 uma-offline（代码与 token 所在仓），本仓只存本表、分类清单与守门规则；
   产物落 uma-assets-01…07 的**新 Release（tag 带 android- 前缀）**，永不覆盖既有 iOS Release。
2. 不按资源类型各写一个 workflow：一个参数化 `fetch-android.yml`（workflow_dispatch，
   输入 resource_type + shard），类型差异全在下表与分类清单里，避免重回 60-workflow 摊大饼。
3. 每个类型先过门禁 job（抽样 platform=13 + 格式枚举），门禁红灯不启动全量分片。
   抽样发现 ASTC 6x6 占多数 → 立即停，先按 DIRECTION_CHANGE 决策（离线转码或回运行时解码）。
4. 分片按清单顺序切，每片 ≤2000 文件且 ≤500 MiB；单 job 超时 120 分钟、workspace 只留本片。
   并行度 max-parallel=8，concurrency 按类型+分片分组且 upload 步骤不 cancel，防 Release 资产冲突。
5. 下载脚本逐文件校验：HTTP 200 + Content-Length + UnityFS 魔数；断点续跑跳过已存在且大小相符文件。
6. claims-guard 保持独立自动 workflow（PR/push 触发）；资源 workflow 一律手动触发，不设 schedule。
   跨仓上传素材 Release 用细粒度 PAT（仅 uma-assets-* 的 contents/releases 写权限）。

## 每种资源的分配

| 类型（resource_type） | 清单前缀（iOS 代理规模） | 目标仓新 Release | 优先序 | 本类型门禁/特注 |
|---|---|---|---|---|
| sample-verify | 每类型抽 3 包（共 ~24 包） | 不落 Release，只回传报告 | P0 | platform 全为 13；记录 Texture2D 格式直方图与块尺寸分布；任一类型 6x6 过半即对该类型红灯 |
| android-2d | bg 1667/1023MiB、chara 20725/568MiB、supportcard 1680/568MiB、guide 342/403MiB、atlas 136/44MiB | uma-assets-02-2d-art `android-2d-20261214` | P1 | UI/立绘直接决定大厅画面，先行验证「满帧直传」收益 |
| android-3d-env | 3d/env 4850/1199MiB、3d/envparam 1145/13MiB、single 814/86MiB、home 3674/59MiB | uma-assets-07-3d-env `android-env-20261214` | P1 | 场景渲染需要的环境包；04 仓旧 iOS 卷保留不覆写 |
| android-story | story/data 54143/1212MiB、story 其余子类 ~5817/723MiB、sourceresources/story 128/42MiB | uma-assets-05-story `android-story-20261214` | P2 | 文件多在 story/data：分片按 2000 文件切约 27 片；文本类另与既有 story 导出对账 |
| android-3d-chara | 3d/chara 38642/2559MiB、sourceresources/3d 17252/1672MiB | uma-assets-01-3d-chara `android-chara-20261214` | P2 | 角色模型+贴图；格式门禁重点看贴图块尺寸（期望 ETC2） |
| android-3d-motion | 3d/motion 95524/2433MiB、3d/motionse 12446/24MiB | uma-assets-03-3d-motion `android-motion-20261214` | P3 | 文件数最多、多为小文件：分片改按总字节切（每片 500MiB ≈ 20 片），下载并发 24 |
| android-misc | outgame 6302/636、lipsync 40469/625、live 2090/355、race 4914/177、cutt 1995/130、gacha 636/120、gachaselect 1986/92、mob 2854/66、uianimation 4944/522、item/paddock/announce/loginbonus/font 约 1905/41MiB | uma-assets-06-misc `android-misc-20261214` | P3 | 杂项兜底桶；lipsync 文件数大但体积小，同 motion 按字节分片 |
| android-effect | 3d/effect 7503/277MiB、3d/indirectlightshafts 10/2MiB、sourceresources/flash 159/38MiB、sourceresources/cutt 211/15MiB、sourceresources/uiunityanimation 30/6MiB、sourceresources/uieffect 383/4MiB | uma-assets-05-story `android-effect-20261214` | P3 | 与 HANDOFF 五仓口径一致（05 含 3D 特效）；量小，可与 P2 并行 |
| android-source | sourceresources 余项（已分配给 chara/story/effect 的除外） | uma-assets-06-misc `android-source-20261214` | P4 | 源资源杂项，最后扫尾；先核对前缀清单无遗漏再启 |
| android-movie | movie 清单 495 条（packs/android 已实测） | 独立既有 fetch-movie 链路（勿与 assetbundle 分片混） | P4 | USM 容器独立校验（明文视频、音频 cri_mask），不走 UnityFS 魔数门禁 |

## 流水线（单 workflow 内 job 顺序）

1. `resolve`：取根清单 → Android 分支 → assetbundle 分类清单体；产出本类型分类 JSON
   （name/hash/size/prefix）存 artifact，并回传总文件数/总字节（分母，写进 job summary）。
2. `sample-gate`（仅每个类型首跑）：抽 3 包解析 platform 与 Texture2D 格式枚举；
   结果不过 → 后续分片 job 全部跳过，结论按流程登记为 reported/open 的反证候选。
3. `fetch-shard` ×N（matrix）：下载→魔数校验→本片 tar（≤500MiB）→上传本仓 artifact 或直传 Release 资产。
4. `reconcile`：汇总各片 results.json，分母对账（期望文件数/字节 vs 实收，fail 必须 0），
   产出 `<type>-reconcile.json`；对账红灯时该类型 Release 视为不可信，不更新 CLAIMS。
5. `register`（人工 PR）：把对账结果写回 uma-claims-guard 的 CLAIMS/INDEX，
   新增 claim 引用 run id 与对账文件；CI 不自动改 main 上的结论文件。

## 明确不给 CI 的活

- 解密/索引/格式普查在分片 job 内顺带做（魔数、计数、抽样格式），不另开 workflow；
  全量普查脚本留 tools/，需要时手动 dispatch 同一 workflow 的指定 job。
- 引擎构建与单测沿用既有 engine-apk / engine-test，不在本表扩张。
- claims-guard 不下载任何资源，只校验结论与索引一致性。
