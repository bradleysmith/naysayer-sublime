# Naysayer for Sublime Text

A dark teal-and-tan colour scheme and matching UI theme for Sublime Text,
ported from the Emacs theme
[`naysayer-theme.el`](https://github.com/nickav/naysayer-theme.el) by Nick
Aversano — itself described upstream as a *"dark green blue color scheme with
tan colors, inspired by Jonathan Blow's compiler livestreams."*

Provides both halves of a Sublime look:

| File | Covers |
|---|---|
| `naysayer.sublime-color-scheme` | the editor: syntax highlighting, selection, caret, line highlight, gutter, minimap, ANSI console colours |
| `naysayer.sublime-theme` | the chrome: sidebar, tabs, status bar, quick panel, tooltips, scrollbars |
| `assets/` | tiny textures used by the theme (sidebar separator line) |

## Screenshots

![Editor and sidebar](screenshots/sublime.png)

## Install

### Manual

Clone this repository into your Sublime Text `Packages` directory:

```sh
git clone https://github.com/bradleysmith/naysayer-sublime.git \
  "${XDG_CONFIG_HOME:-$HOME/.config}/sublime-text/Packages/Naysayer"
```

(macOS: `~/Library/Application Support/Sublime Text/Packages/Naysayer`,
Windows: `%APPDATA%\Sublime Text\Packages\Naysayer`.)

### Package Control

Once listed, install **Naysayer** from Package Control.

## Activate

Open `Preferences -> Settings` and add to your User settings:

```jsonc
{
    "theme": "naysayer.sublime-theme",
    "color_scheme": "naysayer.sublime-color-scheme"
}
```

> **Use the bare file names.** Do **not** write
> `"Packages/Naysayer/naysayer.sublime-theme"`. Sublime resolves bare names by
> searching every installed package, but a fully-qualified path can make the
> theme load in a partially-resolved state where the sidebar text is rendered
> invisible (the rows are still there and clickable, just unreadable).

## Palette

Every value is taken directly from `naysayer-theme.el`.

| Purpose | Colour | Emacs source |
|---|---|---|
| Background | `#062329` | `default` face background |
| Foreground | `#d1b897` | `text` |
| Comments, docs | `#44b340` | `font-lock-comment-face` |
| Strings | `#2ec09c` | `font-lock-string-face` |
| Constants, numbers | `#7ad0c6` | `font-lock-constant-face` |
| Variables, parameters | `#c1d1e3` | `font-lock-variable-name-face` |
| Types, punctuation, preprocessor | `#8cde94` | `font-lock-type-face` |
| Keywords, builtins, functions | `#ffffff` | `font-lock-keyword-face` |
| Current line | `#0b3335` | `hl-line` |
| Gutter, borders, inactive text | `#126367` | `line-fg` |
| Selection | `#d1b897` on `#062329` | `region`, re-coloured |
| Error / warning | `#ff0000` / `#ffaa00` | `error` / `warning` |
| Monokai primaries | `#F92672` `#E6DB74` `#FD971F` `#66D9EF` `#A1EFE4` `#AE81FF` `#FD5FF0` | `naysayer-theme-*` defcustoms |

The UI theme is built on Sublime's bundled `Adaptive.sublime-theme` and only
reassigns its colour variables, so it inherits Adaptive's layout and metrics.

## Troubleshooting

**Sidebar text is invisible but the files are still clickable.** You used a
fully-qualified `Packages/...` path in `"theme"` — switch to the bare file name
(see [Activate](#activate)).

**Colours look slightly off after editing the files.** Sublime caches compiled
themes; restart Sublime.

## Credits

- **Nick Aversano** — original `naysayer-theme.el`.
- **Brad Smith** — the Sublime Text port.

## License

GPL-3.0-or-later, so as to match Nick's license for the Emacs theme. See [LICENSE](LICENSE).
