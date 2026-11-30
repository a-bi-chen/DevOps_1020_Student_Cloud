# AI_USAGE.md

本仓库的 AI 使用说明分两层：

- 期末材料阶段：`docs/final/AI_USAGE.md`，说明报告/汇报排版、图表和一致性检查中的 AI 辅助范围与人工核对方式。
- 各阶段个人记录：`docs/students/<学号>/e8-e10/AI_USAGE.md`、`e11-e12/AI_USAGE.md`、`e13-e14/AI_USAGE.md`，按成员记录工具、日期、用途和本人验证内容。

共同原则：

- AI 不代替成员执行实验、提交 commit、创建 PR、触发 GitHub Actions 或操作云服务器。
- 报告中的 `job_id`、`trace_id`、CI run id、commit SHA、测试结论和 SHA256 均来自实际运行，没有由 AI 生成或改写。
- 预跑样例、教师项目和 A/B 交叉结果分别标注来源，不把样例写成正式联调结果。
- 未加入 Ruleset 的检查不写成“已强制”，未完成的链路不写成“已完成”。
- 提交包不包含真实 `.env`、Grafana 密码、GitHub Token 或其他密钥。
