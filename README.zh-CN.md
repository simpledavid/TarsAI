# tarscase1

基于 [Lody](https://github.com/LodyAI/Lody) 的本地 Coding Agent 桌面工作空间。

首版沿用 Lody 的 Electron 桌面端、本地 CLI、ACP 适配器，以及项目、会话、
文件、代码差异和终端能力。托管后端及私有 Web 应用不包含在公开源码中。

[浅色工作区实机截图](branding/tars-paper-preview.png) · [深色工作区实机截图](branding/tars-orbit-preview.png)

## 开发

使用 `package.json` 要求的 Node 版本和 pnpm 10.20.0：

```sh
git clone --recurse-submodules https://github.com/simpledavid/tarscase1.git
cd tarscase1
corepack pnpm install --frozen-lockfile
corepack pnpm start:local
```

Agent 数据保存在 `~/.tars`，桌面偏好使用独立的 `Tars Desktop` 目录。
开发时可用 `LODY_DATA_DIR="$PWD/.tars-dev-data"` 指定测试数据目录。
不会自动迁移 Lody 或旧 Swift Tars 的数据。

首版使用 `tars://` 会话链接和 `tars-local://` 本地协议，关闭自动更新及发布。
内部 `@lody/*`、`LODY_*`、ACP/MCP 名称暂时保留，以保持上游兼容。
数据目录、协议名和更新设置的取舍见[桌面隔离设计记录](.agents/notes/implemented/architecture/2026-11-29-tars-fork.zh.md)。

构建及检查命令见 [英文说明](README.md)，范围和验证记录见 [TARS.md](TARS.md)。

Windows 下运行 `corepack pnpm build:electron:win`，安装包会生成在
`apps/electron/dist/`。也可以直接启动 `apps/electron/dist/win-unpacked/tarscase1.exe`。

本地 Apple Silicon 开发包：先执行 `corepack pnpm build`，再运行
`corepack pnpm --dir apps/electron run package:dev:mac-arm64`。
产物为 `apps/electron/dist/mac-arm64/tarscase1.app`，使用临时签名，未做 Apple 公证。

基线：`f958e5cd6ac7551a5e2e47b497d44c01caf633c5`。
tarscase1 自有源码及修改采用 [Apache-2.0 许可证](LICENSE)。第三方组件沿用各自的许可证，详见[第三方声明](THIRD_PARTY_NOTICES.md)。
桌面版包含 AGPL-3.0-only 的 Flock WASM。分发桌面安装包前，请查阅[商用与分发说明](COMMERCIAL_USE.md)。
iOS 客户端源自 Innei 及 lody-ios 贡献者，Android 也使用其协议运行时。[移动端许可与致谢](apps/mobile/README.md#credits-and-origins)
