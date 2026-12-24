# gloamingdev

Colorschemes for editors, terminals, coding agents, and browsers.

**[Explore and preview all themes](https://gloamingdev.github.io/)**

## Themes

| Theme | Description | Variants | Repository |
|---|---|---|---|
| **gloaming** | High-contrast semantic syntax highlighting ported from Dekirisu's Rust Themes and extended across languages. | Dawn, Rainbow, Entropy (dark + light) | [gloamingdev/gloaming](https://github.com/gloamingdev/gloaming) |
| **karazuri** | Ink for the floating world. Kanagawa-inspired dark, darker, and mid-light palettes with companion Hangi fonts. | Umi, Yoru, Kami | [gloamingdev/karazuri](https://github.com/gloamingdev/karazuri) |
| **miramare** | Warm, brownish dark theme based on franbach/miramare with refined terminal and diff colors. | Miramare | [gloamingdev/miramare](https://github.com/gloamingdev/miramare) |

## Neovim quickstart

Every theme repository is a standalone Neovim plugin at its root:

```lua
{ "gloamingdev/gloaming", lazy = false, priority = 1000 }
{ "gloamingdev/karazuri", lazy = false, priority = 1000 }
{ "gloamingdev/miramare", lazy = false, priority = 1000 }
```

All other app ports live under `ports/` inside each theme repository.
