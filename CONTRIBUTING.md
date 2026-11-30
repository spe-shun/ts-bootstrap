# Contributing to TS/JS Runner & Debugger

## Run the extension locally

Use Node.js 22 and Yarn Classic 1.22.22 to match CI. Install the locked dependencies from the repository root.

```sh
yarn install --frozen-lockfile
```

Open the repository folder in VS Code and install the recommended workspace extensions. In **Run and Debug**, select **Run Extension** and press **F5**. In the new Extension Development Host window, open a saved JavaScript file and choose **Run TS/JS**. To test debugging, set a breakpoint on an executable line and choose **Debug TS/JS**.

Command registration lives in [src/extension.ts](src/extension.ts). Runtime selection and launch behavior live in [src/scripts](src/scripts). If you change a command title or a setting, update the matching entries in the English, Simplified Chinese, and Japanese `package.nls*.json` files.

## Check a change

| Command | What it checks |
| --- | --- |
| `yarn lint:check` and `yarn format:check` | ESLint and Prettier checks for the source tree |
| `yarn test:unit` | Compiles the TypeScript tests and exercises runtime selection and launch behavior with a mocked VS Code API |
| `yarn test` | Downloads VS Code and runs the extension host integration suite. On headless Linux, use `xvfb-run -a yarn test` |
| `yarn test:debug` | Launches an installed desktop VS Code to test the real debugger in a temporary workspace |
| `yarn vsce package --no-dependencies` | Builds the production bundle and writes an installable `.vsix` to the repository root |

The `yarn test` pretest script runs ESLint with fixes. Review any source changes it makes. To run the same suite interactively, select **Extension Tests** in VS Code and press **F5**.

For debugger changes, run `yarn test:debug`. It prints the diagnostics directory, including `result.json`. To use specific installations, set `TS_BOOTSTRAP_E2E_VSCODE` to the VS Code executable, `TS_BOOTSTRAP_E2E_NODE` to the Node executable, or `TS_BOOTSTRAP_E2E_TSX` to a `tsx` package directory. The runner installs `tsx@4` in its temporary workspace if it cannot find a fixture.

## Report a bug or open a pull request

For a bug report, include a small script, the command you chose, the output you saw, and the result you expected. Include your OS, VS Code, extension and Node.js versions. For a TypeScript file, include the `tsx` version as well. [Open an issue](https://github.com/spe-shun/ts-bootstrap/issues/new/choose)

For a pull request, describe the user-visible change and how you tested it. If a command or setting changes, update both the [English README](README.md) and the [Chinese README](README.zh-CN.md).
