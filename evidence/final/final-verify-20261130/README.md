# 2026-11-30 期末复跑记录

在云主机 `iZbp106a3t3mzz3nfabub1Z` 上，对 `main` = `d2be8c5cc191088d1213259a5ba4f3d5eecb22c4` 的克隆执行期末检查。仓库工作区在运行前为空，运行后 `git status` 只显示本地 `user.name` / `user.email` 配置。

## 环境

见 `environment.txt`：

- Ubuntu 22.04，Python 3.10.12，GNU Make 4.3，gcc 11.4.0
- Docker 29.1.3，Docker Compose 2.29.2

## 命令与结果

| 日志 | 命令 | 结果 |
|---|---|---|
| `e11e12.log` | `python3 run_e11e12.py test` | `Ran 17 tests`，`OK`，退出码 0 |
| `e13e14.log` | `python3 -m unittest discover -s labs/e13e14/tests -p "test_*.py" -v` | `Ran 10 tests`，`OK`，退出码 0 |
| `e7.log` | `python3 -m unittest discover -s tests/e7 -p "test_*.py" -v` | `Ran 6 tests`，`OK`，退出码 0 |
| `e8e10-tests.log` | `python3 -m unittest discover -s labs/e8e10 -p test_profile.py -v` | `Ran 15 tests`，`OK`，退出码 0 |
| `e8e10-build.log` | `python3 run_lab.py build` | 退出码 0，镜像 `course-e8e10:241880375` 构建成功 |

合计 48 项通过。

## 运行前置条件

`run_e11e12.py` 和 `run_lab.py` 在启动时读取 `git config --local user.name` 作为学号。首次运行未配置时，两个入口在启动阶段退出；失败原因是命令直接返回 `git config --local user.name` 退出码 1，首次失败输出未单独保留。本次在克隆内执行：

```bash
git config --local user.name 241880375
git config --local user.email 241880375@users.noreply.github.com
```

之后重新运行，结果如上。该配置只写入本地 `.git/config`，没有进入提交。

## 与提交包 30 项记录的关系

`evidence/final/final-checks-241880375-20261130.tar.gz` 记录的是提交包生成时的 30 项（E11–E12 14、E13–E14 10、E7 6）。本次复跑把 E11–E12 的 17 项全部执行，并补跑 E8–E10 的 15 项，因此总数为 48。两份记录的测试范围不同，均保留原始输出。
