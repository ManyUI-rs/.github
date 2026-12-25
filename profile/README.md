<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ManyUI-rs/.github/main/brand/manyui-on-dark.svg">
    <img alt="ManyUI-rs" src="https://raw.githubusercontent.com/ManyUI-rs/.github/main/brand/manyui-on-light.svg" width="370">
  </picture>
</h1>

**Describe an interaction once, present it in every interface.**

ManyUI-rs is an experimental Rust toolkit. An application builds a *document*: a validated tree of widgets with public text. Renderers draw that document in a terminal, a line console, a web page, a Linux KMS screen or a desktop window. Whatever the person does comes back to the application as an *intent*. A renderer never executes anything: the application owns its state and decides.

- **One model, many renderers:** `manyui-core` has no I/O and no toolkit. The CLI, TUI, web, web-terminal, KMS and desktop adapters all draw the same documents.
- **The host owns the state:** values, expansion, focus requests and text entries all live in the application. Each change is a new revision of the screen, and stale intents are refused.
- **Accessible by construction:** every widget has a text equivalent, colour is never the only cue, everything works from the keyboard, and the graphical adapters expose an accessibility tree.
- **Safe text:** text is public by default. Untrusted text (logs, notes) is marked, escaped and kept apart, and secrets never enter a document.
- **Permissive:** MIT, with a permissive dependency tree only.

| Repository | What it holds |
|---|---|
| [manyui-rs](https://github.com/ManyUI-rs/manyui-rs) | The workspace: `manyui-core`, `manyui-json`, `manyui-cli`, `manyui-tui`, `manyui-app`, `manyui-cells`, `manyui-gate` |
| [specification](https://github.com/ManyUI-rs/specification) | The draft requirements (MUI-001 onwards) and architecture notes |
| [manyui-raster](https://github.com/ManyUI-rs/manyui-raster) | The pixel renderer shared by the KMS and desktop backends |
| [gui-desktop](https://github.com/ManyUI-rs/gui-desktop) | `manyui-desktop`: winit + softbuffer + AccessKit |
| [manyui-kms](https://github.com/ManyUI-rs/manyui-kms) | An experimental Linux KMS platform |
| [web](https://github.com/ManyUI-rs/web) | The browser adapter: a WebAssembly engine and a DOM component |
| [webterminal](https://github.com/ManyUI-rs/webterminal) | Documents drawn as a console cell grid in a page |
| [console](https://github.com/ManyUI-rs/console), [core](https://github.com/ManyUI-rs/core), [tui](https://github.com/ManyUI-rs/tui), [nixos](https://github.com/ManyUI-rs/nixos) | Documentation-only starting points |

Status: experimental. Names, API and formats are not stable, and nothing is released on crates.io yet. See <https://manyui-rs.github.io>.
