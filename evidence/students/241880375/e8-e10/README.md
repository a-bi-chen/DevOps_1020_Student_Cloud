# 张海洋 241880375 E8–E10 证据索引

本目录是索引，不复制 CI 原始文件。E8–E10 的原始产物按运行归档在仓库 `work/` 下，避免同一份日志在仓库中出现两次。

## 原始证据

| 运行 | 位置 | 说明 |
|---|---|---|
| E8 A 轨，Actions run `41662015872` | `work/e8-A-ci-41662015872/` | `baseline.json`、`incremental.json`、BuildChecker 的 clean/build、Make DB、strace、actual/declared 图与 findings |
| E9 A 轨，Actions run `41663999896` | `work/e9-A-ci-41663999896/` | C0、C1、C2、C3 JSON，构建日志与源文件快照 |
| E10 A 轨，Actions run `41663999896` | `work/e10-A-ci-41663999896/` | 六场景 × 5 次，`results.csv` 30 行、`gate.json`、`performance-summary.csv`、终态 BuildChecker |
| 两次独立检验 | `work/e8e10-A-verification/` | 增量 vs 全量、BuildChecker vs GCC、同一提交两次 CI 运行的语义比较 |

每个目录内的 `README.md` 记录了 run id、headSha、镜像、命令和 artifact 限制。E8/E9 的 artifact 生成时工作流未设置 `include-hidden-files: true`，下载的 `project/` 不含 `.git`；该限制已在对应 README 中写明，没有用现有文件补造“完整历史”。

## 个人材料

- `docs/students/241880375/e8-e10/个人报告.md`
- `docs/students/241880375/e8-e10/ADR.md`
- `docs/students/241880375/e8-e10/AI_USAGE.md`

个人测试类：`StudentE9A`、`StudentE13A241880375` 等，位于 `labs/e8e10/test_profile.py`。2026-11-30 复跑 15 项 `test_profile.py` 全部通过，日志在 `evidence/final/final-verify-20261130/e8e10-tests.log`。

## 说明

报告附录 A 中 `evidence/students/241880375/e8-e10/` 的指向以本索引为准；原始数字和日志在 `work/`，本目录只负责建立路径对应关系。
