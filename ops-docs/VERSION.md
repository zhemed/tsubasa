# 版本与发布规则

## 上游基线

- 最后对齐的上游发布：`310.34`（2026-12-23）
- 基线提交：`d6cf4c093d4a83f612ddde01053c2f8f82f99070`（2026-12-24）
- 上游 tag（`v310.29`、`v310.30`、`v310.34` 等）原样保留，仅作历史与溯源。

## 自有版本线

| 对象 | 形式 | 说明 |
|---|---|---|
| 版本号 | `310.34+own.N` | 前缀 `310.34` 是最后一次对齐的上游版本；`N` 为自有迭代号，从 1 递增 |
| git tag | `v310.34-own.N` | tag 中 `+own.` 写作 `-own.` |
| 版本源 | `version/VERSION` | 单行纯文本，当前为 `310.34+own.1` |

- 线协议兼容由握手中的 `crypto.Version` 与能力协商决定，与版本字符串无关。
- 若以后合并到新的上游基线（例如 `310.44`），把前缀改为 `310.44+own.1`，并在 CHANGELOG 和本文档记录。
- `tools/release/next.sh` 与 `tools/release/LAST` 是上游的构建号工具，仅作历史保留，**不用于**自有版本线。

## 发布步骤

1. 修改 `version/VERSION`（例如 `310.34+own.1`），提交到 `main`。
2. 打并推送 tag：
   ```bash
   git tag v310.34-own.1
   git push origin v310.34-own.1
   ```
3. `.github/workflows/release.yml` 会校验 `version/VERSION` 与 tag 一致，构建
   `linux/amd64`、`linux/arm64` 两个包，附上 `SHA256SUMS-<version>`，创建 GitHub Release。
4. 发布后跑一次 `stars.yml`（workflow_dispatch）更新 README 图表。

## 发布范围

本仓只发布 Linux：`linux/amd64`、`linux/arm64`。其他平台保留源码支持与手动构建能力，
但不在发布 workflow 中，也不需要 `WINTUN_DIR`。
