# aws-iam-authenticator

[English version](./README.md)

A tool to use AWS IAM credentials to authenticate to a Kubernetes cluster

[![x-cmd/install — aws-iam-authenticator Code Quality Monitoring Repo Card](https://x-cmd.com/repo-card/aws-iam-authenticator.svg?lang=zh)](https://x-cmd.com/install/aws-iam-authenticator)

## 安装

```sh
x install aws-iam-authenticator
```

## 代码洞察

合计: **12,193** 行代码（覆盖前 5 种语言、共 **121** 个文件）。

| 语言 | 代码 | 注释 | 空行 | 文件数 |
|------|-----:|-----:|-----:|------:|
| Go | 10,264 | 1,641 | 1,466 | 83 |
| Sh | 966 | 297 | 219 | 16 |
| Yaml | 768 | 170 | 39 | 20 |
| Makefile | 155 | 31 | 37 | 1 |
| Python | 26 | 1 | 2 | 1 |

## OpenSSF Scorecard 评分

总评分: **6.9 / 10**

评分最低的几项:

- **CII-Best-Practices** (0/10) — no effort to earn an OpenSSF best practices badge detected
- **Pinned-Dependencies** (4/10) — dependency not pinned by hash detected -- score normalized to 4
- **Fuzzing** (0/10) — project is not fuzzed

## 源代码

- **上游仓库**: <https://github.com/kubernetes-sigs/aws-iam-authenticator>
- **许可证**: Apache-2.0

## 发布

- **最新版本**: `v0.7.25` (2026-12-04)
- **最近提交**: 2026-12-04
- **Release 含资产**: 8 个

## 流行度

- **Star**: 2,337 · **Fork**: 458 · **开放 issue**: 303 · **贡献者**: 549

## 累计统计

- **发布数**: 71 · **已合并 PR**: 537 · **开放 PR**: 10 · **已关闭 issue**: 295 · **开放 issue**: 8 · **提交数**: 1059

## 最近活动

| 时间窗口 | 起始 | 发布 | 已合并 PR | 开放 PR | 已关闭 issue | 开放 issue | 提交 |
|---|---|---:|---:|---:|---:|---:|---:|
| 30d | 2026-11-26 | 1 | 2 | 1 | 0 | 2 | 2 |
| last60d | 2026-10-27 | 1 | 2 | 1 | 0 | 3 | 3 |
| 90d | 2026-09-27 | 5 | 12 | 3 | 0 | 3 | 14 |
| last180d | 2026-06-29 | 7 | 20 | 8 | 1 | 5 | 26 |
| 360d | 2025-12-31 | 15 | 54 | 10 | 2 | 5 | 77 |
| last720d | 2025-01-05 | 27 | 153 | 10 | 3 | 5 | 357 |

## Release 资产

| 资产 | 大小 | 目标平台 |
|------|-----:|----------|
| [authenticator_0.7.25_checksums.txt](https://github.com/kubernetes-sigs/aws-iam-authenticator/releases/download/v0.7.25/authenticator_0.7.25_checksums.txt) | 759 B | `other` |
| [aws-iam-authenticator_0.7.25_darwin_amd64](https://github.com/kubernetes-sigs/aws-iam-authenticator/releases/download/v0.7.25/aws-iam-authenticator_0.7.25_darwin_amd64) | 33.4 MiB | `native/darwin/x64` |
| [aws-iam-authenticator_0.7.25_darwin_arm64](https://github.com/kubernetes-sigs/aws-iam-authenticator/releases/download/v0.7.25/aws-iam-authenticator_0.7.25_darwin_arm64) | 31.1 MiB | `native/darwin/arm64` |
| [aws-iam-authenticator_0.7.25_linux_amd64](https://github.com/kubernetes-sigs/aws-iam-authenticator/releases/download/v0.7.25/aws-iam-authenticator_0.7.25_linux_amd64) | 32.6 MiB | `native/linux/x64` |
| [aws-iam-authenticator_0.7.25_linux_arm64](https://github.com/kubernetes-sigs/aws-iam-authenticator/releases/download/v0.7.25/aws-iam-authenticator_0.7.25_linux_arm64) | 30.3 MiB | `native/linux/arm64` |
| [aws-iam-authenticator_0.7.25_linux_ppc64le](https://github.com/kubernetes-sigs/aws-iam-authenticator/releases/download/v0.7.25/aws-iam-authenticator_0.7.25_linux_ppc64le) | 32.1 MiB | `other` |
| [aws-iam-authenticator_0.7.25_linux_s390x](https://github.com/kubernetes-sigs/aws-iam-authenticator/releases/download/v0.7.25/aws-iam-authenticator_0.7.25_linux_s390x) | 33.6 MiB | `other` |
| [aws-iam-authenticator_0.7.25_windows_amd64.exe](https://github.com/kubernetes-sigs/aws-iam-authenticator/releases/download/v0.7.25/aws-iam-authenticator_0.7.25_windows_amd64.exe) | 33.3 MiB | `native/win/x64` |

## 发行版状态

在 [repology.org](https://repology.org/project/aws-iam-authenticator) 上共有 **67** 个发行版报告此项目。**9** 个 ✅ 已是最新上游版本，**12** 个 ⚠️ 使用旧版本。

| 发行版 | 版本 | 状态 |
|--------|------|------|
| Homebrew | `0.7.25` | ✅ latest |
| Nix unstable | `0.7.24` | ⚠️ outdated |

## 改进这些数据

aws-iam-authenticator 的安装元数据由 [x-cmd/install](https://github.com/x-cmd/install) 索引维护——这是一份由 x-cmd 在安装时读取的精选 YAML 包列表。如果 `aws-iam-authenticator` 缺失、过期，或安装行为有问题，欢迎在该 repo 提 issue 或 PR：

- **提交 issue**: <https://github.com/x-cmd/install/issues/new>
- **编辑包条目**: <https://github.com/x-cmd/install/edit/main/aws-iam-authenticator.yml>（或索引实际使用的路径）

本页面的数据（card / loc / scorecard / release）由 [x-cmd-install-action](https://github.com/x-cmd-install/x-cmd-install-action) 自动采集，每日重新生成。**安装行为**（版本选择、平台差异、依赖处理）的改进应提交到上游索引。

_数据快照: `data/card/261226.yml` · 2026-12-26T06:56:36Z._
