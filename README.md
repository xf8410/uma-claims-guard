# uma-claims-guard

结论仓的机器护栏：限制的不是「能得出什么结论」，而是「改结论的门槛」。
改方向可以，但必须留痕且可复验——反证三件套（复现命令、原始输出、被证伪的证据编号）
+ supersedes + commit。靠对话叮嘱不算数，CI 红灯才算数。

## 四层护栏

| 层 | 文件 | 作用 |
|---|---|---|
| L0 入口 | `AGENTS.md` | agent 启动必读的行为规则（四条铁律），不写结论 |
| L1 机读 | `CLAIMS.json` | 每条现行结论带 id/claim/evidence/status/supersedes/commit/invalidates，可校验 |
| L2 流程 | `templates/DIRECTION_CHANGE.md` | 推翻实测/切换路线/改目标口径时复制到根目录填写，缺项不合并 |
| L3 硬校验 | `.github/workflows/claims-guard.yml` + `scripts/claims-guard.mjs` | 数字自洽、索引一致、淘汰不回引用、方向变更 diff 校验 |

## CLAIMS.json 字段

- `id`：稳定标识，禁止删除（只能 supersede）。
- `claim`：结论文字。verified/decision 结论禁止原地改字，须新增 claim 并 supersede。
- `evidence`：本地路径或 URL 列表；本地路径必须真实存在。
- `status`：`verified`（实测）/ `reported`（仅文档记录）/ `inferred`（推理）/ `open`（未闭环）/ `decision`（决策）/ `superseded` / `deprecated`。
- `supersedes` / `invalidated_by`：取代关系双向一致。
- `counter_evidence`：被推翻时的反证说明；`commit`：引入/推翻该结论的提交短 sha。
- `depends_on`：依赖的其它 claim；verified 不得依赖 open/reported/inferred。
- `requires_before_direction_change`：推翻本结论前必须先关闭的验证 claim。
- `numbers`：`parts+total` 算术自洽、`ratios` 分子≤分母、`counts` 计数字段。
- `progress`：`{done, total}`，open 且 done=total 会被判错（应升级状态）。
- `verification_needed`：reported/open 必须填写的补证要求。
- `verification`：复验留痕（level / rechecked_at / method）。

## 本地运行

```sh
node scripts/gen_index.mjs        # INDEX.json 与 CODE_INDEX 生成块过期时先跑这个
node scripts/claims-guard.mjs     # 全量校验
node scripts/guard-selftest.mjs   # 反例自检：护栏必须能让坏改动变红
```

## 仓间关系

- 本仓：结论登记与守门规则（CLAIMS 的权威副本）。
- xf8410/uma-research：合并结论文档（01-07 篇 + DEPRECATED + CODE_INDEX）。
- xf8410/uma-offline：源码与 ci/ 原始证据文档。
- uma-assets-01…07：素材仓只读，不在本仓改动范围。

## 分支保护（仓主手动一键设置，缺此开关 CODEOWNERS 不强制）

Settings → Rules → Rulesets（或 Branches）：对 `main` 启用：

1. Require a pull request before merging；Dismiss stale pull request approvals。
2. Require review from Code Owners（锁住 CLAIMS.json / AGENTS.md 等，见 `.github/CODEOWNERS`）。
3. Require status checks to pass：队列中必须有 `claims-guard`；要求分支与 main 同步。
4. Block force pushes；Require linear history 按仓习惯二选一。

改机/adb 类高风险操作单独开分支并走 PR，不得直推 main。

## 当前种子结论的复验口径

种子条目源自 uma-research HANDOFF.md（ef0e35dc），经 2026-12-14 独立复验后分级，
过程与差异见 [ci/REVERIFY_20261214.md](ci/REVERIFY_20261214.md)：
实测过的标 verified，只有文档记录的标 reported，推理标 inferred，
安卓分支纹理格式标 open（抽样 3 包闭环）。
