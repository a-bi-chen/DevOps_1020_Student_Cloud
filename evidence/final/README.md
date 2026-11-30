# 期末项目过程证据

本目录归档 2026-11-30 期末演示和复跑的原始证据，与 `docs/final/` 中的报告、汇报和索引对应。

## 文件

| 文件 | 内容 | SHA256 |
|---|---|---|
| `microservices-live-241880375-20261130.tar.gz` | 微服务正常、停机、恢复、超时四场景，含请求、状态、容器日志、Prometheus 导出 | `c4d597fbedb2a63fd9cf95e0d7fa510001ea3f36415570321ec9bd934d6b46ce` |
| `final-checks-241880375-20261130.tar.gz` | 提交包内测试记录，E11–E12 14 项、E13–E14 10 项、E7 6 项 | `1128da823491eb0f1f78a8dada8b90301d8b59a7ed27968d557da703a9004ba9` |
| `final-verify-20261130/` | 2026-11-30 在 `main` 克隆上的 48 项复跑记录与环境信息 | 见 `final-verify-20261130/README.md` |
| `github-evidence.json` | GitHub API 快照：main、四套工作流与 artifact、PR、Issue、Ruleset | `b7018bb71d616dad58eca079ffc04f7930563157dfa8d1b75e50ced73e224bf2` |

## 说明

- 两个测试包的范围不同：`final-checks` 是 30 项提交包记录，`final-verify` 是本次复跑的 48 项（多出 E8–E10 15 项，E11–E12 为 17 项）。两份都保留原样，没有互相替代。
- 微服务证据包中的 `live-run-summary.json` 汇总四个场景的 `job_id`、`trace_id`、终态、尝试次数和耗时；`work/*/status.json` 是单次任务状态。
- 所有 `job_id`、`trace_id`、SHA256 都来自实际运行；本目录没有补造或改写。

校验：

```bash
cd evidence/final
sha256sum -c SHA256SUMS
```
