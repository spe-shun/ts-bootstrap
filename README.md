# TS/JS Runner & Debugger

Run the JavaScript or TypeScript file you have open in VS Code. When you need to see how a value changed, set a breakpoint and debug the same file with Node.js. Both commands work without a `launch.json`.

[![Install from Visual Studio Marketplace](https://img.shields.io/badge/VS_Code-Install_extension-007ACC)](https://marketplace.visualstudio.com/items?itemName=spe-shun.ts-bootstrap)
[![CI](https://github.com/spe-shun/ts-bootstrap/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/spe-shun/ts-bootstrap/actions/workflows/ci.yml)
[![MIT license](https://img.shields.io/badge/license-MIT-555)](LICENSE.txt)
· [简体中文](README.zh-CN.md)

![Illustrated debug session paused on line 3 of demo.ts. The Variables pane shows prices of 12, 18 and 30, and a total of 60.](docs/images/debug-preview.png)

## Try it on one file

Install the extension in VS Code 1.73 or later. You can also install it from your terminal with `code --install-extension spe-shun.ts-bootstrap`.

Open a project folder in VS Code and save the following as `demo.ts`. TypeScript files need Node.js 18+ and `tsx`. If your project doesn't already have `tsx`, run `npm install --save-dev tsx@4` in the project. To try the example with just Node.js, save it as `demo.js`.

```ts
const prices = [12, 18, 30]
const total = prices.reduce((sum, price) => sum + price, 0)
console.log(total)
```

1. With the file active, choose **Run TS/JS** from the Command Palette. You can also choose **Run** from the menu at the top right of the editor. The terminal prints `60`.
2. Click the gutter beside `console.log(total)` to set a breakpoint, then choose **Debug TS/JS**. Open **Variables** to inspect `total`. Press **Continue** to see `60` in the Debug Console.

## Commands

| Command Palette | Action |
| --- | --- |
| **Run TS/JS** | Run the active file in the integrated terminal. |
| **Debug TS/JS** | Start the VS Code debugger on the active file. |
| **Run TS/JS with ...** | Choose an installed Node.js version and run the file. |
| **Debug TS/JS with ...** | Choose an installed Node.js version and debug the file. |

The version picker reads nvm installations on macOS, Linux and WSL, or nvm-windows on Windows. Supported entry files are `.js`, `.cjs`, `.mjs`, `.ts`, `.cts` and `.mts`. For JSX, TSX or browser applications, use your project’s run command.

## Settings

| Setting | Default | When to change it |
| --- | --- | --- |
| `ts-bootstrap.debugConsole` | `internalConsole` | Choose `integratedTerminal` to type into a program that reads stdin, such as a `readline` prompt. |
| `ts-bootstrap.executeInCurrentDirectory` | `true` | Set to `false` to resolve relative paths from the file’s directory. The default uses the workspace folder containing the file. |

Both settings can be set per workspace folder. Files outside a workspace always run from their own directory. For Node.js lookup, missing `tsx`, or stopping a running file, see the [runtime and troubleshooting guide](docs/runtime.md).

## Project

[Contributing and local development](CONTRIBUTING.md) · [Report an issue](https://github.com/spe-shun/ts-bootstrap/issues/new/choose) · [Changelog](CHANGELOG.md)
