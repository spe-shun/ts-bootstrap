# Runtime and troubleshooting

[Quick start](../README.md) · [简体中文](runtime.zh-CN.md)

## Which Node.js runs my file?

Run and Debug start the same Node.js executable. By default, the extension finds `node` on the VS Code extension host’s `PATH`. The version picker uses installations managed by nvm on macOS, Linux and WSL, or nvm-windows on Windows. The script inherits the environment with the selected Node.js directory first on `PATH`.

If `node` works in a terminal but the extension cannot find it, your shell profile may be setting `PATH` after VS Code starts. Quit VS Code and reopen it from a shell where `node --version` works, or use the version picker. Log `process.execPath` and `process.version` in your script to see which runtime started it.

## Where does TypeScript find tsx?

TypeScript files need Node.js 18 or later and the `tsx` loader. The extension searches in this order.

1. The nearest `node_modules/tsx`, starting in the script’s directory and walking up through its parents. This also finds a dependency installed at a monorepo root.
2. The global packages of the selected Node.js installation.
3. A `tsx` installation visible on `PATH` and compatible with the selected Node.js environment.

If the loader is missing, you can add `tsx@4` to your project’s development dependencies. Alternatively, accept the extension’s prompt to install `tsx@4` globally. The installer needs an open workspace folder and the npm CLI bundled with the selected Node.js. If either is missing, install `tsx` manually and run the file again.

## Where does Run start, and how do I stop it?

Use `process.cwd()` to check where the script resolves relative file paths. By default this is the workspace folder containing the file, including in a multi-root workspace. Set `ts-bootstrap.executeInCurrentDirectory` to `false` to use the file’s directory. Files outside a workspace always use their own directory.

Inside a workspace, Run launches a VS Code task for each file. Rerunning a file stops its previous run. Other files can keep running. To stop one manually, choose **Tasks: Terminate Task** in the Command Palette and select its task. Outside a workspace, Run opens a dedicated terminal that shows the exit code and stays open until you press Enter.

## How do I inspect values or give my program input?

Debug opens the Debug Console and captures standard output and error as text. Pause at a breakpoint and use **Variables** or **Watch** to expand an object. For a script that reads stdin or needs a TTY, set `ts-bootstrap.debugConsole` to `integratedTerminal` and start a new debug session. Enter input in the terminal.

TypeScript launches may show `--import` or `--loader`, depending on the Node.js version. Node uses these options to load `tsx`. VS Code’s JavaScript debugger honors your breakpoints and exception settings. If it pauses inside a loader, inspect the exception message and call stack for the import that failed.
