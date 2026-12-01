# Gruvbox Material for Orca

Warm dark and light application themes using Gruvbox Material's **Material**
foreground palette and **Medium** background contrast, with matching syntax and
terminal colors.

Select **Gruvbox Material Dark Medium** or **Gruvbox Material Light Medium**
in Appearance, and select the corresponding theme in terminal settings.

Both themes use uniform panel backgrounds: Dark uses `#282828`, Light uses
`#fbf1c7`. The editor, file sidebar, project sidebar, cards, popovers and terminal
share that background. Subtle warm borders separate panels.

## Installation

Find **Gruvbox Material for Orca** by **piter75** in Orca's plugin catalog.
The plugin requires Orca **1.4.245 or newer**.

You can also install from this Git repository through Orca's plugin settings:

```text
https://github.com/piter75/orca-gruvbox-material-theme
```

## UI colors

Version 1.1.0 adds Material colors for more of Orca's interface:

- Uniform tab backgrounds, normal/muted tab text, and an accent-colored active-tab indicator.
- Warm split dividers with an accent-colored hover state.
- Material blue links, green/red diffs, and Material Git file-status colors.
- Five chart colors: yellow, green, blue, purple, and orange.

Use Orca **1.4.246 or newer** for the expanded UI colors. Orca 1.4.245 ignores
the new UI tokens and retains its existing appearance; chart colors also apply
there. The manifest keeps the existing minimum version for compatibility.

In v1.1.0, Dark uses upstream Material diff surfaces. Light uses slightly
lighter versions to preserve Orca's required chat-diff contrast.
Character and gutter tints are derived by Orca from the green/red hues.
Workspace selection, host badges, chat surfaces, syntax highlighting, and
terminal palettes retain their existing behavior.

## Development and releases

This repository contains one content-only plugin, with its manifest at the root.
No build or dependency installation is needed. Normal Git branches and Orca
worktrees can be used to develop both appearances together.

To preview a local checkout, add the repository folder under **Settings →
Plugins → Development folders…**, or run:

```sh
orca plugin dev load /path/to/orca-gruvbox-material-theme
```

The development folder overrides the installed plugin with the same identity.
Remove it from Development folders, or run `orca plugin dev unload` with the
same path, to return to the installed catalog release.

Validate with Orca 1.4.246 or newer:

```sh
orca plugin validate .
```

Before publishing a release, update `version` in `orca-plugin.json`, commit the
plugin changes, and validate the committed tree. Push a matching `vX.Y.Z` tag.
The public repository carries the `orca-plugin` topic for automatic community
discovery. Check its listing status at
[onorca.dev/plugins/piter75/orca-gruvbox-material-theme](https://www.onorca.dev/plugins/piter75/orca-gruvbox-material-theme).

## Native chat and selection

The `chat-styling` branch previews the following colors in Orca 1.4.285.

| Role | Dark Medium | Light Medium |
| --- | --- | --- |
| User message and code block | `#3a3735` | `#f2e5bc` / `#f4e8be` |
| Bold text | Material yellow `#d8a657` | Darkened Material red `#a33d3d` |
| Secondary text | Lightened Material gray `#b1a18c` | `#726559` |
| Inline code fill, text and border | `#373432` / `#89b482` / `#5a524c` | `#f8edc3` / `#416c51` / `#ddccab` |
| Chat selection fill and text | `#4f422e` / `#d4be98` | `#f1d9b5` / `#654735` |
| Editor selection | Material yellow at 22% | Material red at 18% |

Keep **Match terminal interface** off in the chat appearance settings to preview
these colors with proportional chat text. The editor selection is translucent
so search matches can show through it. Diff line fills are translucent too, so
Monaco's selection shows through on added and removed lines. On the editor
background they reproduce the v1.1.0 line colors. Dark uses lower-opacity
changed-character tints to keep selected text readable. Light uses slightly
darker diff text to preserve contrast on the chat code-block surface.

Orca 1.4.285 has no public token for the overall native chat canvas. Light
inherits the app background, `#fbf1c7`. Dark mixes 5% of the app foreground
into the app background, giving approximately `#31302e` beside the uniform
`#282828` panels.
[Orca 1.4.285 theme tokens](https://github.com/stablyai/orca/blob/v1.4.285/docs/reference/plugin-theme-tokens.md)

## Variants

The plugin includes the upstream **Material** foreground palette and **Medium**
background contrast. Soft/Hard backgrounds and Mix/Original foreground palettes
are not included. Uniform panel backgrounds are the only layout delivered.

The panel layout was inspired by
[sainnhe/gruvbox-material-vscode at `91ff2deaecd2e89ec95ab488f4aee3f614f54031`](https://github.com/sainnhe/gruvbox-material-vscode/tree/91ff2deaecd2e89ec95ab488f4aee3f614f54031).

## Palette mapping

The palette and highlight mappings come from
[sainnhe/gruvbox-material at `11d779b26a9ab2b3db8c22c6ac9fb6e8ed4fea79`](https://github.com/sainnhe/gruvbox-material/tree/11d779b26a9ab2b3db8c22c6ac9fb6e8ed4fea79).
This is an unofficial Orca port, with the app token and TextMate scope mappings
maintained here.

| Orca role | Upstream palette role |
| --- | --- |
| App and editor background | `bg0` |
| Sidebar and project sidebar | `bg0` |
| Cards, popovers, secondary and muted surfaces | `bg0` |
| Hover, selected rows, terminal selection | `bg3` |
| Main text | `fg0` |
| Muted text | `grey2` |
| Inputs | Dark: `bg1`; Light: `bg3` |
| Panel borders | Dark: `bg3`; Light: `bg5` |
| Primary action and focus ring | Dark: `yellow`; Light: `red` (primary action adjusted below) |

Two Light app colors are darkened to satisfy Orca's 4.5:1 text contrast floor:
primary red is `#b94747` instead of `#c14a4a`, and muted text is `#726559` instead
of `#7c6f64`. Syntax colors retain the upstream palette and meet Orca's 3:1
syntax contrast floor on the editor background.

The syntax mapping uses red keywords, orange storage modifiers, operators and
tags, green strings and functions, yellow types and escapes, purple booleans,
numbers and decorators, aqua constants, blue variables and links, and italic
`grey1` comments.

Boolean rules target `constant.language.boolean`, `constant.language.true`, and
`constant.language.false`; storage modifiers use `storage.modifier`. Their
appearance depends on the scopes exposed by each language tokenizer. A tokenizer
that combines them with general keywords cannot distinguish these colors.

Terminal ANSI slots follow upstream's terminal mapping, including identical
normal and bright colors. Black uses Dark `bg5` / Light `fg0`, white uses Dark
`fg0` / Light `bg5`, and cyan uses `aqua`. The terminal background, foreground,
cursor and selection use `bg0`, `fg0`, `fg0` and `bg3`, respectively.

## Attribution

Gruvbox Material is MIT licensed, Copyright (c) 2020 sainnhe. The upstream notice
and the Orca port's license are included in [LICENSE](LICENSE).

The cover is an illustrative editor preview rendered from the plugin JSON,
rather than a captured Orca session.
