# 运行环境与排错

[快速开始](../README.zh-CN.md) · [English](runtime.md)

## 脚本用的是哪个 Node.js？

运行和调试使用同一个 Node.js 可执行文件。默认从 VS Code 扩展宿主的 `PATH` 查找 `node`。手动指定版本时，macOS、Linux 和 WSL 使用 nvm 管理的版本，Windows 使用 nvm-windows 管理的版本。脚本继承启动环境，选定的 Node.js 目录排在 `PATH` 首位。

如果终端里能执行 `node`，扩展却找不到，可能是 shell 启动后才设置了 `PATH`。退出 VS Code，再从能执行 `node --version` 的终端重新打开，或使用扩展的版本选择命令。在脚本中打印 `process.execPath` 和 `process.version` 可以确认实际使用的路径和版本。

## TypeScript 从哪里加载 tsx？

运行 TypeScript 文件需要 Node.js 18 或更高版本和 `tsx` 加载器。扩展按以下顺序查找。

1. 从脚本所在目录逐级向上，查找最近的 `node_modules/tsx`。这也适用于将依赖安装在根目录的 monorepo。
2. 所选 Node.js 的全局包目录。
3. `PATH` 中可见且适用于所选 Node.js 环境的 `tsx` 安装。

找不到加载器时，可以将 `tsx@4` 添加到项目的开发依赖，也可以接受扩展提示，全局安装 `tsx@4`。扩展安装时需要有打开的工作区文件夹，并能找到所选 Node.js 自带的 npm。缺少其中一项时，可以手动安装 `tsx` 后重新运行。

## 脚本从哪个目录运行？如何停止？

在脚本中查看 `process.cwd()`，可以确认读写相对路径时使用的目录。默认使用文件所属的工作区文件夹，多根工作区也按这个规则选择。将 `ts-bootstrap.executeInCurrentDirectory` 设为 `false` 可切换到文件所在目录。工作区外的文件始终使用文件所在目录。

在工作区内，每个文件有独立的运行任务。重新运行同一文件时，扩展会先停止该文件上一次运行，其他文件可以继续运行。要手动停止，可在命令面板搜索“终止任务”，选择对应文件的任务。工作区外的文件在专用终端运行，结束后显示退出码，按回车即可关闭。

## 调试时怎样查看对象或输入内容？

调试默认打开调试控制台，以文本形式显示标准输出和标准错误。需要展开对象时，可以在断点处暂停，打开“变量”或“监视”。如果脚本读取标准输入或需要 TTY，将 `ts-bootstrap.debugConsole` 设为 `integratedTerminal`，重新开始调试后在终端中输入。

调试 TypeScript 时，启动命令里可能出现 `--import` 或 `--loader`。Node.js 根据版本使用相应参数加载 `tsx`。VS Code 的 JavaScript 调试器遵循你的断点和异常断点设置。如果停在加载器内部，可以查看异常消息和调用堆栈，定位导入失败的位置。
