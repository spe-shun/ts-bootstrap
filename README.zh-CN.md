# TS/JS Runner & Debugger

在 VS Code 里直接运行当前打开的 JavaScript 或 TypeScript 文件。想知道某个值是怎么算出来的，就在同一文件打个断点，用 Node.js 调试。两种操作都无需配置 `launch.json`。

[![在 Visual Studio Marketplace 安装扩展](https://img.shields.io/badge/VS_Code-Install_extension-007ACC)](https://marketplace.visualstudio.com/items?itemName=spe-shun.ts-bootstrap)
[![CI](https://github.com/spe-shun/ts-bootstrap/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/spe-shun/ts-bootstrap/actions/workflows/ci.yml)
[![MIT 许可证](https://img.shields.io/badge/license-MIT-555)](LICENSE.txt)
· [English](README.md)

![调试示意图。demo.ts 在第 3 行断点暂停，变量面板中 prices 为 12、18、30，total 为 60。](docs/images/debug-preview.png)

## 试着运行一个文件

在 VS Code 1.73 或更高版本安装扩展，也可以在终端执行 `code --install-extension spe-shun.ts-bootstrap`。

在 VS Code 中打开项目文件夹，将下面的代码保存为 `demo.ts`。运行 TypeScript 需要 Node.js 18+ 和 `tsx`。如果项目还没有 `tsx`，在项目中执行 `npm install --save-dev tsx@4`。想只用 Node.js 试跑，可以把文件保存为 `demo.js`。

```ts
const prices = [12, 18, 30]
const total = prices.reduce((sum, price) => sum + price, 0)
console.log(total)
```

1. 打开这个文件，在命令面板选择 **运行 TS/JS**，或从编辑器右上角的菜单选择 **运行**。终端会输出 `60`。
2. 点击 `console.log(total)` 左侧的行号边栏设置断点，再选择 **调试 TS/JS**。暂停后，在 **变量** 面板中查看 `total` 的值。按 **继续**，即可在调试控制台看到 `60`。

## 命令

| 命令面板 | 作用 |
| --- | --- |
| **运行 TS/JS** | 在集成终端运行当前文件。 |
| **调试 TS/JS** | 用 VS Code 调试器调试当前文件。 |
| **运行 TS/JS（指定 Node）** | 选择一个已安装的 Node.js 版本，再运行当前文件。 |
| **调试 TS/JS（指定 Node）** | 选择一个已安装的 Node.js 版本，再调试当前文件。 |

版本选择器在 macOS、Linux 和 WSL 中读取 nvm 安装的版本，在 Windows 中读取 nvm-windows 安装的版本。支持的入口文件为 `.js`、`.cjs`、`.mjs`、`.ts`、`.cts` 和 `.mts`。JSX、TSX 或浏览器应用请使用项目自身的启动命令。

## 设置

| 设置项 | 默认值 | 何时调整 |
| --- | --- | --- |
| `ts-bootstrap.debugConsole` | `internalConsole` | 调试需要键盘输入的脚本（例如使用 `readline`）时，切换到 `integratedTerminal`。 |
| `ts-bootstrap.executeInCurrentDirectory` | `true` | 默认在文件所属的工作区文件夹中运行。若要从脚本所在目录解析相对路径，设为 `false`。 |

这两项设置都可以按工作区文件夹指定。工作区外的文件始终从自身所在目录运行。遇到找不到 Node.js、缺少 `tsx` 或需要停止脚本等问题，可查阅[运行环境与排错](docs/runtime.zh-CN.md)。

## 参与项目

[贡献与本地开发](CONTRIBUTING.md) · [反馈问题](https://github.com/spe-shun/ts-bootstrap/issues/new/choose) · [更新日志](CHANGELOG.md)
