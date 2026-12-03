gloaming is a colorscheme ported from [Dekirisu's Rust Themes](https://github.com/dekirisu/vscode-rust-themes) for VS Code and extended from Rust to other languages. It has three variants, each in dark and light.

Each kind of Rust item gets its own color, and `unsafe` code, `async` code and macros stand out. gloaming maps the same roles onto tree-sitter captures and LSP semantic tokens, so TypeScript, Python, C, Lua, Go, Markdown and HTML get them too.

| Variant | Accent | Description |
|---|---|---|
| Dawn | `#DDB177` | The default. Gold keywords, cyan structs and enums, blue functions, bold definitions. |
| Rainbow | `#5AD8B2` | Separate colors for variables, fields and parameters. Teal keywords, purple types. |
| Entropy | `#37C0F7` | Blue keywords, pink brackets and operators, red types, italic functions. No bold. |

## Ports

| Where | Repository |
|---|---|
| Neovim | [nvim](https://github.com/gloamingdev/nvim) |
| Firefox | [firefox](https://github.com/gloamingdev/firefox) |
| Zen Browser | [zen](https://github.com/gloamingdev/zen) |
| T3 Code | [t3code](https://github.com/gloamingdev/t3code) |
| Ghostty | [extras](https://github.com/gloamingdev/extras) |

## How it's made

Every color comes from one file, [`palette.json`](https://github.com/gloamingdev/palette/blob/main/palette.json) in [gloamingdev/palette](https://github.com/gloamingdev/palette), and every port is generated from it. The dark variants are imported from the upstream VS Code themes. The light variants are computed from them, keeping each hue and matching each color's contrast.

The colors come from [vscode-rust-themes](https://github.com/dekirisu/vscode-rust-themes) by Dekirisu, released under the MIT license.
