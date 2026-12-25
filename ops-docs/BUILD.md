# 构建与发布

## 环境

- Go 1.27.3 或更高（以 `go.mod` 为准）。
- 发布二进制为静态、CGO-free。
- 本仓发布只面向 Linux（amd64、arm64）。

## 本地检查

```sh
go build ./...
go vet ./...
go test ./...
```

## 本地打发布包

```sh
deploy/build-release.sh 310.34+own.1 linux/amd64 linux/arm64
```

产物在 `dist/`：

- `tsubasa-<version>-linux-<arch>.tar.gz`
- `SHA256SUMS-<version>`

`deploy/build-release.sh` 的默认目标已改为 `linux/amd64 linux/arm64`。
脚本仍保留 Windows/macOS/FreeBSD 的打包分支，但不在本仓发布范围内；
Windows 目标才需要 `WINTUN_DIR`，我们的发布流程不使用它。

## GitHub Actions

| workflow | 触发 | 作用 |
|---|---|---|
| `ci.yml` | push / PR | Linux、Windows 构建与 `go vet`；在 Linux 上交叉构建并 vet macOS |
| `mac-adapter.yml` | 相关路径变更 / 手动 | macOS 网络适配器测试 |
| `release.yml` | tag `v*-own.*` | 校验版本、构建 Linux 包、创建 GitHub Release |
| `stars.yml` | 每日 / 手动 | 把 stars/forks 图推到 `stats` 分支 |

## 发版

1. 改 `version/VERSION`，提交并推送 `main`。
2. `git tag v<版本号，+own 写成 -own>`，`git push origin <tag>`。
3. 等 `release` workflow 完成并核对 GitHub Release 资产与 `SHA256SUMS`。
