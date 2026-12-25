# 独立维护声明

> 决策（2026-12-25）：本仓 `zhemed/tsubasa` 是 tsubasa 的**唯一权威来源**，
> 代码、构建脚本、发布流水线和文档都在本仓；不再跟随上游。

## 1. 决策声明

- **唯一权威来源**：`zhemed/tsubasa`（<https://github.com/zhemed/tsubasa>）。
- **不跟随上游**：不配置常驻的上游 remote，不做定时/自动同步，不自动接受上游变更。
- **上游基线**：`AFK-in-RL/tsubasa` 的 `main` 提交
  `d6cf4c093d4a83f612ddde01053c2f8f82f99070`（2026-12-24）；最后对齐的上游发布为
  `310.34`（2026-12-23）。完整提交历史和上游 tag 已随本仓导入，仅作溯源。
- **后果（必须知晓）**：
  1. 上游的新功能、性能改进、安全修复**不会自动到达**本仓；
  2. 是否搬运某个上游提交由我们判断，属于非常态动作（见 §3）；
  3. 依赖层面的漏洞风险由我们自担（见 §4）；
  4. 协议兼容性责任在我们：线格式兼容由握手中的 `crypto.Version` 与能力协商决定，升级需自行测试；
  5. 反过来，本仓改动拥有完全控制权，不会被上游推送覆盖。

## 2. 版本与发布

- 自有版本线：`310.34+own.N`；git tag：`v310.34-own.N`。详见 [VERSION.md](VERSION.md)。
- 版本源：`version/VERSION`；`version/version.go` 的默认值为 `310.34+own-dev`。
- 只发布 **Linux（amd64、arm64）**；其他系统保留源码支持，但不在发布流水线中。
- 发布由 tag 触发的 `.github/workflows/release.yml` 完成，产物和校验和挂到 GitHub Release。

## 3. 逃生通道：确需上游某个提交/修复时（非常态）

仅当出现“上游有我们必须拿到的东西”（如关键安全修复）时才走，用完即拆：

```bash
git remote add upstream-tmp https://github.com/AFK-in-RL/tsubasa.git   # 临时，名字带 -tmp
git fetch upstream-tmp --tags
git switch -c port/upstream-$(date -u +%Y%m%d)                         # 临时分支
git cherry-pick <提交>          # 或 git merge upstream-tmp/main，按需选择
# 评审：看 diff、跑 go vet ./... / go test ./...（Go 1.27.3+）
git switch main
git merge --no-ff port/upstream-$(date -u +%Y%m%d)
git remote remove upstream-tmp  # 用完必须移除
```

约束：

- **不要**把上游设成常驻 remote；**不要**做定时/自动同步；
- 搬运的每个提交都要在提交信息里写清来源（上游 commit）与理由；
- 不要用上游的 release tag 发我们的版本；自有发布只用 `v310.34-own.N` 这类 tag；
- 上游 tag 保留在本仓只作历史，不做自动更新。

## 4. 依赖安全自查（脱离上游后由我们自担）

Go module：

```bash
go list -m -u all      # 可升级依赖
go mod verify          # 模块缓存完整性
govulncheck ./...      # 已知漏洞扫描（按调用可达性）
```

- 频率：每月一次；重大 CVE 通告时立即；每次依赖变更后重跑。
- `govulncheck` 未安装时：`go install golang.org/x/vuln/cmd/govulncheck@latest`。
- 发现问题三步：评估可达性 → 升级依赖并重新测试/构建 → 记录；升级属于改代码，需当轮明确授权。

## 5. 许可与署名

- 本仓继承上游的 [PolyForm Noncommercial License 1.0.0](../LICENSE) 与 [NOTICE](../NOTICE)，
  保留原始版权与 Required Notice。
- 本仓**不授予、也无权授予商业许可**；商业使用需联系原作者 AFK-in-RL
  （<https://github.com/AFK-in-RL/tsubasa/issues>）。
- 编译产物与发布包必须随附 `LICENSE`、`NOTICE` 与第三方许可证（发布脚本自动处理）。
