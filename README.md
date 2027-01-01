# Urkel VS Code Language Support

This extension lives in `https://github.com/mackoj/urkel-vscode-lang`. It makes VS Code recognize `*.urkel` files as the `urkel` language and launches `urkel-lsp` while you edit.

## Setup flow

1. Build `urkel-lsp` from [urkel-tools](https://github.com/mackoj/urkel-tools):

   ```bash
   git clone https://github.com/mackoj/urkel-tools.git
   cd urkel-tools
   swift build -c release --product urkel-lsp
   ```

2. Install or run this extension from the `mackoj/urkel-vscode-lang` repository:

   - press `F5` to launch an Extension Development Host, or
   - package a `.vsix` and install it in VS Code.

3. Point the extension at the server binary in VS Code settings:

   ```json
   {
     "urkel.languageServer.path": "/path/to/urkel-tools/.build/release/urkel-lsp"
   }
   ```

   You can also use `~/.mint/bin/urkel-lsp` if you installed the binary with Mint.

## Create a `.vsix`

From this folder, run:

```bash
npm run vsix
```

That writes a packaged extension into `./dist/` with a filename like `urkel-language-support-0.0.1.vsix`.

## What it does

- Registers `*.urkel` as a language.
- Adds a syntax grammar and editor configuration for `urkel`.
- Starts `urkel-lsp` over stdio.
- Forwards diagnostics, hover, completion, formatting, semantic tokens, and code actions to VS Code.

## Verifying it works

Open a `.urkel` file in VS Code. The file should use the `urkel` language id, and the extension should launch `urkel-lsp` automatically. If you edit the file and `urkel-lsp` is connected correctly, diagnostics and completions should appear in the editor.

## Notes

The parser and validator live in [`mackoj/urkel`](https://github.com/mackoj/urkel), and the server in
[`mackoj/urkel-tools`](https://github.com/mackoj/urkel-tools). This extension only launches the server binary and speaks LSP to it.
