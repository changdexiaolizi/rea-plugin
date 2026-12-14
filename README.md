# REA 逆向插件 / REA Reverse Engineering Plugin

把 [REA](https://rea.tools) 逆向工程引擎接入 WorkBuddy。你可以让助手拆开一个程序、网页或安装包，找到某个功能背后的代码，并把证据摆出来。

## 包含什么

- **连接器 `rea`**：本地 stdio MCP 服务，通过 `npx -y rea-agents@7.0.0 mcp` 启动，无需授权、无需密钥。
- **技能 `reverse-engineer-anything`**：REA 官方工作流，覆盖原生二进制、JS/Electron、.NET、Android、固件、浏览器与抓包证据。

## 前置条件

- 本机装有 Node.js 20+，`npx` 可用。首次连接会从 npm 下载 `rea-agents`，需要联网。
- 分析原生 exe/dll 时还需要自己准备 Ghidra 12.2+、IDA、Hopper 或 Kuna，并设置对应环境变量。REA 不会替你安装这些商业或第三方工具。
- JS/Electron 应用、网站、.NET、Android 与抓包分析不依赖上面的反编译器。

## 怎么用

安装并信任连接器后，直接说：

- 「用 REA 看看这个 Electron 应用的复制功能是怎么实现的」
- 「帮我逆向这个 exe，找出它校验序列号的位置」
- 「用 REA 分析这个网页的加速规则，然后写一个可玩版本」

## 授权

连接器不访问远程服务，不需要填任何密钥。如果 REA 回报需要授权或连接失败，请停止重试并检查 Node/npx 环境。

## 许可与出处

插件封装代码遵循 MIT。捆绑的技能与参考资料来自 [morluto/rea](https://github.com/morluto/rea)（MIT）；第三方组件保留各自许可，详见 REA 项目的 `THIRD_PARTY_NOTICES.md`。图标为本插件自动生成，可自行替换 `ai.workbuddy/assets/icon.svg`。

## English

A WorkBuddy plugin wrapping the REA reverse-engineering engine. It bundles a local stdio MCP connector and REA's official `reverse-engineer-anything` skill. Requires Node.js 20+ and `npx`; no credentials are needed. Native binary decompilation requires a caller-supplied Ghidra/IDA/Hopper/Kuna provider.
