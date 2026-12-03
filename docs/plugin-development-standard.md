# Firefly 插件施工规范

这份规范适用于 `firefly-plugins` 的新插件、已有插件更新和市场维护。投稿与审核规则见 [CONTRIBUTING.md](../CONTRIBUTING.md)。动手前先确定目标宿主版本和发布线，有跨线需求就分开验证。

## 1. 开工：先选发布线

| 目标宿主 | 仓库分支 | 目录与产物 |
| --- | --- | --- |
| Firefly 1.1.x | `main`（v1） | 根目录 `registry.json`；安装 ZIP 由 GitHub Release 分发 |
| Firefly 1.2.0 | `marketplace-v2`（v2） | [v2 目录](https://github.com/Firefly-0423/firefly-plugins/blob/marketplace-v2/marketplace/registry.json) 与该分支 `marketplace/packages/*.ffplugin` |

别把 v1 的 Release ZIP 和 v2 的仓库分发路径混用。市场目录版本和插件 API 版本也不是一回事；插件以目标宿主契约为准。先在任务或 PR 里写清插件 ID、目标宿主、改动范围、权限及预计验证方式。

## 2. 施工：目录、接口与权限

1. 使用 Node.js 24，在目标分支上执行 `npm ci`。新插件用 `npm run new-plugin <id>` 起步；ID 使用小写字母、数字和连字符，不与已登记插件重名。维护已有插件时保留原 ID，避免破坏升级路径。
2. 在 `plugins/<id>/` 中维护 `manifest.json`、`index.cjs`、`README.md`、`LICENSE` 和 `catalog.json`。manifest 按 [schema](../schema/manifest.schema.json) 和 [宿主契约](../schema/host-contract.json) 填写，设置 `defaultEnabled: false`；README 写用途、用法、限制与权限，catalog 写实际提供的能力。
3. 按宿主 API 注册工具，卸载时注销；工具入口验证参数，测试正常、失败和边界输入。纯工具可参考 [text-stats](../plugins/text-stats/index.cjs)。如含独立窗口，另验关闭、重开和停用；如改持久化数据，另验旧数据读取和失败后恢复。
4. 默认离线、无文件读写、无命令执行。确需额外权限时，在 manifest 支持的范围内如实声明，给工具配置实际风险级别，并在 README、catalog 和 PR 里明确理由、访问范围以及拒绝授权后的行为。不要绕开宿主审批，不接受混淆代码、运行时下载的可执行代码或提交真实密钥、个人数据。
5. UI 或运行时附加资源走 `package-files.json` 的 `files` 白名单：上限 128 项，每项不超过 2 MiB，仅普通 UTF-8 文本；不接受符号链接、隐藏路径、越界路径或大小写重复项。引用第三方代码或资源时保留许可证、版权与来源，固定版本并记录本地修改。

## 3. 验收：从源码到安装包

**v1（在 `main` 的工作分支）**

```bash
npm ci
npm test
npm run build
npm run check
```

插件或包内容变更时，审查重新生成的根目录 `registry.json` 并随源码提交；不要手填 SHA-256，也不要提交 `dist/`。纯文档改动若不影响生成结果，不改目录或插件版本。

**v2（在 `marketplace-v2` 的工作分支）**

```bash
npm ci
npm test
npm run build:repository-catalog
npm run check
```

检查 `marketplace/registry.json`、对应 `.ffplugin` 与 SHA-256 一致；不要把本地预览当成已发布版本。`npm run check` 在 v2 还会核对 v1 目录和 vendored SDK，失败先定位对应产物，不用手工改哈希来消除差异。

涉及窗口、权限、宿主交互或安装包时，在目标 Firefly 版本做一次真实安装：确认安装后默认停用，再验证启用、核心功能、拒绝授权或错误路径，以及停用后的行为。涉及版本升级时另验旧数据和设置。不具备目标宿主时，在 PR 里标明未验证项，不把单测结果写成实机通过。

## 4. 交付：分支、PR 与发布

- 一个分支解决一个问题。不要直推默认分支；向对应发布线开 PR。正文说明改了什么、权限/兼容性是否变化、运行了什么检查、还有哪些没验证。插件改动按 [PR 模板](../.github/PULL_REQUEST_TEMPLATE.md) 自查；纯文档改动注明不涉及插件、目录和发布。
- 本地通过不代表 CI 已通过；以 PR 上 Windows、Linux 的测试和目录校验结果为准。没跑的检查注明原因。
- 已发布版本不可变。任何改变已发布安装包内容的修复（包括包内文案）都要按 SemVer 提升版本，不覆盖已有产物。本地打包、PR 合并和正式发布是三件事。
- v1 合并后，由维护者在确认发布目标与校验结果后手动运行 **Release plugins**；v2 按仓库分发线审核和更新对应包与市场目录，不用 v1 Release 工作流代替。
