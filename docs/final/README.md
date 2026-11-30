# 期末项目交付（P9）

本目录存放 A09 组 2026 年秋季 DevOps 期末项目的报告、汇报和证据索引。报告正文覆盖 E5–E14 的实际完成范围，数据取自仓库、GitHub Actions 和云服务器运行记录。

## 1. 交付文件

| 文件 | 说明 |
|---|---|
| `A09-E5-E14期末项目报告.pdf` | 最终提交版，共 13 页（正文约 9 页，封面、目录和附录另计） |
| `A09-E5-E14期末项目报告.docx` | 可编辑版本，内容与 PDF 一致 |
| `A09-E5-E14期末项目汇报.pdf` | 20 分钟汇报备用 PDF，共 15 页 |
| `A09-E5-E14期末项目汇报.pptx` | 汇报源文件，含演讲者备注 |
| `20分钟汇报讲稿.md` | 按页配时的讲稿和答辩提示 |
| `AI_USAGE.md` | 期末材料阶段的 AI 使用说明 |
| `EVIDENCE_INDEX.md` | 报告结论到仓库、CI、服务器证据的索引 |
| `期末完成情况核对.md` | 四名组员和各阶段交付物的核对记录 |
| `MANIFEST.sha256` | 本目录文件的 SHA256 |

## 2. 版本与 CI

- 报告生成时的 `main`：`d2be8c5cc191088d1213259a5ba4f3d5eecb22c4`（PR #37 合并后）。本目录随期末材料文档 PR（#38 起）合入，只新增文档和证据，不修改运行代码；合入后 `main` 会前进，报告中的 `d2be8c5` 仍指报告生成时的代码基线。
- 候选标签：`v0.9-rc`，注解标签对象 `29fdc92398c8f399872c40d080009bb3c929e80b`，解引用提交 `ee6f7da9568686c9f99ee937a223c7f77a5eb9e6`。
- 该提交上四套工作流同一轮均为 `success`：E7 `45571588305`、E8–E10 `45571588336`、E11–E12 `45571588339`、E13–E14 `45571588332`。
- Ruleset `25866762` 为 active，当前强制 `e7-a-quality-gate` 与 `e8e10-quality-gate`；E11/E13 工作流尚未加入必需检查，报告和汇报均按实际状态写明。

## 3. 证据位置

| 证据 | 位置 |
|---|---|
| 报告与汇报 | 本目录 |
| GitHub main、Actions、PR、Issue、Ruleset 快照 | `evidence/final/github-evidence.json` |
| 2026-11-30 微服务正常/停机/恢复/超时四场景 | `evidence/final/microservices-live-241880375-20261130.tar.gz` |
| 2026-11-30 提交包内测试记录（30 项） | `evidence/final/final-checks-241880375-20261130.tar.gz` |
| 2026-11-30 本次复跑记录（48 项） | `evidence/final/final-verify-20261130/` |
| E8–E10 CI 原始产物 | `work/e8-A-ci-41662015872/`、`work/e9-A-ci-41663999896/`、`work/e10-A-ci-41663999896/`、`work/e8e10-A-verification/` |
| 四人各阶段个人材料 | `docs/students/<学号>/`、`evidence/students/<学号>/` |
| B09 签收复核 | `evidence/students/241880375/e13-e14/b09-signoff-verify-20261124/` |
| B09 补充回归包取样核验 | `evidence/students/241880375/e13-e14/b09-regression-verify-20261125/` |

报告附录 A 中列出的 `evidence/students/241880375/e8-e10/` 在本仓库是一个索引目录，实际原始 CI 产物在 `work/` 下的三个运行目录和 `work/e8e10-A-verification/`；索引文件说明了对应关系，没有复制或改写 CI 原始数字。

## 4. 本次复跑结果

2026-11-30 在云主机 `iZbp106a3t3mzz3nfabub1Z`（Ubuntu 22.04，Python 3.10.12，GNU Make 4.3，Docker 29.1.3）的 `main` 克隆上执行：

| 检查 | 结果 |
|---|---|
| `python3 run_e11e12.py test` | 17 项通过 |
| `python3 -m unittest discover -s labs/e13e14/tests -p "test_*.py" -v` | 10 项通过 |
| `python3 -m unittest discover -s tests/e7 -p "test_*.py" -v` | 6 项通过 |
| `python3 -m unittest discover -s labs/e8e10 -p test_profile.py -v` | 15 项通过 |
| `python3 run_lab.py build` | 退出码 0，镜像 `course-e8e10:241880375` 构建成功 |

合计 48 项通过，原始输出在 `evidence/final/final-verify-20261130/`。提交包中另有一份 30 项记录（E11–E12 14 项、E13–E14 10 项、E7 6 项），两份记录的命令和范围不同，均保留原样，没有互相替代。

## 5. 微服务运行摘要

2026-11-30 使用课程 `Microservice_Lab` 在云服务器运行 api、worker、Prometheus、Grafana 四个容器，端口只绑定 `127.0.0.1`。四个场景均通过 `scripts/lab.py` 核对：

| 场景 | 终态 / 错误码 | 尝试 | 耗时 |
|---|---|---|---:|
| 正常 | `SUCCEEDED` | 1 | 11 ms |
| 停机 | `FAILED` / `DOWNSTREAM_UNAVAILABLE` | 3 | 1,003 ms |
| 恢复 | `SUCCEEDED` | 1 | 3 ms |
| 超时 | `TIMED_OUT` / `DOWNSTREAM_TIMEOUT` | 3 | 7,007 ms |

正常与恢复任务的依赖报告 SHA256 均为 `f977fd00c840276f44eef7027a10ebef5ddeca60d4ba5bdd191ecdb89e148dc2`。证据包 SHA256 为 `c4d597fbedb2a63fd9cf95e0d7fa510001ea3f36415570321ec9bd934d6b46ce`。

## 6. B09 补充回归

2026-11-25 对 B09 提供的 `e13-b1-server-formal-20261124-101140.tar.gz` 取样核验：包 22,261,646 字节，SHA256 `23753210e75b0892663c35e052d7575cd5d00c042ef6ed82c606b9bbdb2abe89`，被测提交 `298ff1366cdd2f4314cce625492fa813f484893f`。C1 `SUCCEEDED`（153 个产物），C2 `STALE_REPORT`，C3 `ARTIFACT_HASH_MISMATCH`，恢复任务 `SUCCEEDED`。核验记录见 `evidence/students/241880375/e13-e14/b09-regression-verify-20261125/`，PR #37 已合入。

该核验不替换 2026-11-23 已签收的 B09 交付包（`cbf90cce…` / `1a1419b6…`），也不改变 A09 的 `v0.9-rc` 指向。

## 7. 复现

```bash
git clone https://github.com/a-bi-chen/DevOps_1020_Student_Cloud.git
cd DevOps_1020_Student_Cloud
git config --local user.name <纯数字学号>
git config --local user.email <GitHub 邮箱>
python3 run_e11e12.py test
python3 -m unittest discover -s labs/e13e14/tests -p "test_*.py" -v
python3 -m unittest discover -s tests/e7 -p "test_*.py" -v
python3 -m unittest discover -s labs/e8e10 -p test_profile.py -v
python3 run_lab.py build
```

E11–E12 和 E8–E10 的入口会读取 `git config --local user.name`，未配置时会在启动阶段退出；这是运行前置条件，不是测试失败。

微服务实验：

```bash
cd <Microservice_Lab>
python3 scripts/lab.py init
docker compose up -d --wait
python3 scripts/lab.py target 1
python3 scripts/lab.py run normal
docker compose down
```

## 8. 已知限制

- Ruleset 只强制 `e7-a-quality-gate` 与 `e8e10-quality-gate`；`e11e12-integration`、`contracts`、`four-services` 已全绿但未设为必需检查。
- B09 的 hello E3 项目完成了 A 侧全量/增量检测和报告交接，但没有进入依赖 1→2 输出的完整 DRAFT/MDFixer 修复链路。
- 当前只支持受控 Make 语法和显式 flags profile，不支持任意 Make 语法。
- E14 与 Microservice_Lab 是单机 Compose 演示，不是生产级高可用、多节点调度或集中日志系统。
- 报告附录 A 的 E8–E10 证据目录以本仓库 `work/` 下的 CI 产物为准，见第 3 节说明。
