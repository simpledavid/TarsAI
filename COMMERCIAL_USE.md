# tarscase1 商用与分发

tarscase1 是基于 Lody 的独立桌面项目。上游基线为 `f958e5cd6ac7551a5e2e47b497d44c01caf633c5`。tarscase1 自有源码及修改采用 [Apache-2.0 许可证](LICENSE)，第三方组件沿用各自的许可证。本次公开提供源码和[本地构建步骤](README.zh-CN.md#开发)。下文说明分发桌面安装包时适用的条件。

## Lody 源码

Lody 主仓的 Apache-2.0 允许商业使用、修改、分发和收费。向他人分发时，附上许可证，在改过的文件标明修改，保留适用的版权、专利、商标及署名声明，并传递上游提供的适用 NOTICE 声明。上游名称可用于说明来源，商标授权或官方背书需要另行取得。tarscase1 使用自己的产品名、图标和项目地址。[上游许可证](https://github.com/LodyAI/Lody/blob/f958e5cd6ac7551a5e2e47b497d44c01caf633c5/LICENSE) · [Apache-2.0 第 4、6 条](https://www.apache.org/licenses/LICENSE-2.0)

若接入 LoroHub LLC 提供的托管服务，账号、席位、订阅及服务使用另受 Lody 服务条款约束。公开源码的许可本身并未授予代售其云服务或共享付费账号的权利。[Lody 官方服务条款](https://lody.ai/terms/)

## 桌面安装包

渲染器直接包含 `@loro-dev/flock-wasm@0.5.0` 的 WebAssembly。macOS arm64 开发包内该文件的 SHA-256 为 `72d3f20b760209bb8e4094bd584accf9f30d4a9249e7e5f87f3cd29a32c93eb8`，与依赖包的 `bundler/flock_wasm_bg.wasm` 一致。其包清单、README 和许可证均标明 AGPL-3.0-only。[Flock 0.5.0 包信息](https://www.npmjs.com/package/@loro-dev/flock-wasm/v/0.5.0)

- **组织内部使用**可继续开发、构建和测试。向客户交付副本，包括免费试用包时，应按实际分发方式履行许可义务。
- **保留 Flock 并收费分发**时，须确定 AGPL 覆盖的结合作品范围，为受覆盖的作品保留授权和声明，并依第 6 条向接收者提供完整对应源码，包括适用的构建与安装脚本。仅有预编译 WASM、许可证或客户无法访问的仓库，均不足以满足对应源码要求。当前尚未验证可重建该版本 WASM 的完整源码交付。
- **闭源分发**前，如预期分发条件与 AGPL 不兼容，需取得相关权利人覆盖该用途的书面许可，或替换相应代码并复核最终安装包。仓库中尚无此类单独授权。
- **网络服务**若运行修改过的 AGPL 程序并允许用户通过网络与该版本交互，第 13 条要求向这些用户提供免费获取该版本对应源码的机会。[GNU AGPLv3 第 5、6、13 条](https://www.gnu.org/licenses/agpl-3.0.html)

## 发布物中的声明

桌面包的 `legal/` 位于应用资源目录（macOS 为 `tarscase1.app/Contents/Resources/legal/`），包含 Lody 许可证、tarscase1 来源和修改说明、上游第三方清单、Flock 与 Electron 许可原文，以及仓库内的相关素材声明。上游第三方清单是生成时的依赖快照。每个拟发布版本仍需按实际包含的包、原生模块、素材和代理组件核对版本、权利人声明与再分发条件。例如 Claude Agent SDK 自带单独条款，调用模型服务还须遵守相应账号及服务条款。[上游第三方清单](THIRD_PARTY_NOTICES.md)

移动端使用独立子模块。iOS 来自 Innei 及 lody-ios 贡献者，Android 也沿用了其协议运行时。发布移动端时须同时遵守对应模块的许可和署名要求。[移动端许可与致谢](apps/mobile/README.md#licenses-and-acknowledgements)
