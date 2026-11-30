# EVIDENCE_INDEX.md

本索引把期末报告和汇报中的主要结论映射到仓库、GitHub 和云服务器上的可复核记录。路径均相对仓库根目录。

## 1. 报告与汇报

| 交付物 | 路径 |
|---|---|
| 期末报告 PDF | `docs/final/A09-E5-E14期末项目报告.pdf` |
| 期末报告 DOCX | `docs/final/A09-E5-E14期末项目报告.docx` |
| 20 分钟汇报 PDF | `docs/final/A09-E5-E14期末项目汇报.pdf` |
| 20 分钟汇报 PPTX | `docs/final/A09-E5-E14期末项目汇报.pptx` |
| 汇报讲稿 | `docs/final/20分钟汇报讲稿.md` |

## 2. 最终 main、PR 与标签

| 项目 | 值 / 位置 |
|---|---|
| 报告生成时 main | `d2be8c5cc191088d1213259a5ba4f3d5eecb22c4` |
| main 最新提交时间 | 2026-11-25T07:52:45Z |
| PR 总数 | 代码基线 d2be8c5 时 35 个（#1–#37，#19、#21 是 Issue）；此后另有期末材料文档 PR（#38 起） |
| main 历史提交 | 171 个 |
| 候选标签 | `v0.9-rc` |
| 标签对象 / 解引用提交 | `29fdc92398c8f399872c40d080009bb3c929e80b` / `ee6f7da9568686c9f99ee937a223c7f77a5eb9e6` |
| Ruleset | ID `25866762`，active |
| 当前必需检查 | `e7-a-quality-gate`、`e8e10-quality-gate` |
| API 快照 | `evidence/final/github-evidence.json` |

## 3. GitHub Actions

`main` 上同一轮四套工作流均为 `success`：

| 工作流 | run id | artifact | 大小 | SHA256 |
|---|---:|---|---:|---|
| E7 A quality gate | 45571588305 | `e7-a-evidence-45571588305-1` | 141,886 B | `fe84ecad5e5df0a8078d8adb34a5c347f1625035a0193d166f8a52256dc97ce3` |
| E8–E10 teaching validation | 45571588336 | `e8e10-evidence-45571588336` | 475,087 B | `ad3c33b12ab5312287a6537267900451b386973cbc96f522122bc34935442e65` |
| E11–E12 integration | 45571588339 | `e11e12-evidence-45571588339` | 343,393 B | `19e7770853f0d740c618e562bad08c1ead730a0469051be5ed284a3ff79f48bf` |
| E13–E14 integration gate | 45571588332 | `e13e14-evidence-45571588332-1` | 232,570 B | `f678d5459e1a8035782d563e4262855a456f7bf3b1e4ed164d78b0221765745f` |

## 4. 真实问题与修复

| 问题 | 证据 |
|---|---|
| Issue #19：B09 `CC ?= cc` / `CFLAGS ?=` 与 `UNSUPPORTED_FLAGS` | `docs/students/241880375/e13-e14/个人报告.md` 第 2.2 节；修复提交 `1eddc28` |
| Issue #21：E14 CI 容器 `dubious ownership` | `docs/students/241880375/e13-e14/个人报告.md` 第 2.3 节；修复提交 `3aba6ee`、`3231950` |

## 5. 2026-11-30 微服务运行

| 场景 | job_id | trace_id | 终态 | 尝试 | 耗时 |
|---|---|---|---|---|---:|
| 正常 | `job-f2765b453f554448a2cc7d571a765dc0` | `trace-479cd6eb9d9a435f953c49b50867e45c` | `SUCCEEDED` | 1 | 11 ms |
| 停机 | `job-10147fbcfef848aaaf59ca859a9a13c7` | `trace-bf7d06dffa4e417ca18db317d2d2d980` | `FAILED` / `DOWNSTREAM_UNAVAILABLE` | 3 | 1,003 ms |
| 恢复 | `job-1ce274edbb1d48dca8f47c7fc32ca7ba` | `trace-7a65dff519e24e51bd54ed67183f2b11` | `SUCCEEDED` | 1 | 3 ms |
| 超时 | `job-95bf96ca4fa64575bdd55a32aef65b53` | `trace-8774bdaba6964cf5be8e46b349f5b0b1` | `TIMED_OUT` / `DOWNSTREAM_TIMEOUT` | 3 | 7,007 ms |

- 运行证据：`evidence/final/microservices-live-241880375-20261130.tar.gz`
- SHA256：`c4d597fbedb2a63fd9cf95e0d7fa510001ea3f36415570321ec9bd934d6b46ce`
- 正常与恢复任务的依赖报告 SHA256：`f977fd00c840276f44eef7027a10ebef5ddeca60d4ba5bdd191ecdb89e148dc2`

## 6. 2026-11-30 测试复跑

提交包内的 30 项记录：

- 证据包：`evidence/final/final-checks-241880375-20261130.tar.gz`
- SHA256：`1128da823491eb0f1f78a8dada8b90301d8b59a7ed27968d557da703a9004ba9`
- E11–E12：14 项；E13–E14：10 项；E7 oracle：6 项。

本次在 `main` 克隆上重新执行 48 项：

- 证据目录：`evidence/final/final-verify-20261130/`
- E11–E12：17 项；E13–E14：10 项；E7 oracle：6 项；E8–E10：15 项。
- `python3 run_lab.py build` 退出码 0，镜像 `course-e8e10:241880375` 构建成功。
- 环境：Ubuntu 22.04，Python 3.10.12，GNU Make 4.3，Docker 29.1.3，Compose 2.29.2。

## 7. B09 交接与签收

| 项目 | 值 / 位置 |
|---|---|
| B09 仓库 | <https://github.com/llxxy-cn/devops-b09> |
| 2026-11-23 回传包 | `a09-e13-b09-server-return-20261122-195038.tar.gz` |
| 回传包字节数 | 154,556,278 B |
| 回传包 SHA256 | `1a1419b6359448b7e39033899d287ed85fd44d0ca054299e238cc55d1645ba33` |
| A09 复核 | 17/17 哈希通过，已签收 |
| 签收复核目录 | `evidence/students/241880375/e13-e14/b09-signoff-verify-20261124/` |

2026-11-24 补充回归包：

| 项目 | 值 |
|---|---|
| 包名 | `e13-b1-server-formal-20261124-101140.tar.gz` |
| 字节数 | 22,261,646 |
| SHA256 | `23753210e75b0892663c35e052d7575cd5d00c042ef6ed82c606b9bbdb2abe89` |
| 被测提交 | `298ff1366cdd2f4314cce625492fa813f484893f` |
| C1 | `SUCCEEDED`，job `job-daf4e29b55a9451caafd13cab4540e44` / trace `trace-04b7fe4d40944bf1a575f7250d95c091`，153 个产物 |
| C2 | `FAILED` / `STALE_REPORT`，无 `candidate.patch` |
| C3 | `FAILED` / `ARTIFACT_HASH_MISMATCH`，无 `candidate.patch` |
| 恢复 | `SUCCEEDED`，job `job-9ecc782bb58347df8db47cc07c153e74` / trace `trace-2b00d7b1e8cc411f9252987975e3f670` |
| A09 核验记录 | `evidence/students/241880375/e13-e14/b09-regression-verify-20261125/` |
| 合并 PR | #37 |

两个 SHA256 分属不同包：`23753210…` 是 B1 专项补充回归包，`03a4f592…` 是 B3 组内门禁汇总包，不在 A09 取样范围。补充回归不替换 2026-11-23 的原签收包。

## 8. 四人个人材料

| 成员 | 文档 | 证据 |
|---|---|---|
| 陈玉熙 241880089 | `docs/students/241880089/` | `evidence/students/241880089/` |
| 高嘉程 241880369 | `docs/students/241880369/` | `evidence/students/241880369/` |
| 马海川 241880374 | `docs/students/241880374/` | `evidence/students/241880374/` |
| 张海洋 241880375 | `docs/students/241880375/` | `evidence/students/241880375/` |

E8–E10 的原始 CI 产物在 `work/e8-A-ci-41662015872/`、`work/e9-A-ci-41663999896/`、`work/e10-A-ci-41663999896/` 和 `work/e8e10-A-verification/`；`evidence/students/241880375/e8-e10/README.md` 是索引，不复制原始数字。

## 9. 已知限制的对应表述

- Ruleset 只强制两个检查：`docs/final/README.md` 第 2、8 节，报告第 3.4 节，汇报第 8 页。
- B09 未进入完整 1→2 输出修复链路：报告第 1.2 节“部分完成”和汇报第 6 页。
- 任意 Make 语法、生产级高可用、多节点调度、Elastic Stack 未实现：报告第 7.3 节和汇报第 15 页。
