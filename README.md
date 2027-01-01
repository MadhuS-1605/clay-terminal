# Clay Terminal

[![Version](https://vsmarketplacebadges.dev/version-short/astechlabs.cc-theme.svg?label=marketplace)](https://marketplace.visualstudio.com/items?itemName=astechlabs.cc-theme)
[![Installs](https://vsmarketplacebadges.dev/installs-short/astechlabs.cc-theme.svg)](https://marketplace.visualstudio.com/items?itemName=astechlabs.cc-theme)
[![Rating](https://vsmarketplacebadges.dev/rating-short/astechlabs.cc-theme.svg)](https://marketplace.visualstudio.com/items?itemName=astechlabs.cc-theme)
[![Open VSX](https://img.shields.io/open-vsx/v/astechlabs/cc-theme?label=open%20vsx)](https://open-vsx.org/extension/astechlabs/cc-theme)

VS Code color themes inspired by a coral terminal aesthetic — dark and light variants, built from real warm-gray/coral design tokens. Coral accent (`#D97757`), semantic highlighting, bracket-pair colors, bracket-pair guide (vertical connector) colors, diff/merge colors, consistent error/warning/info marks across the squiggle, gutter (error/warning), scrollbar, marker-navigation widget (the inline next/previous problem popover), quick-fix lightbulb, inlay hints, inline-suggestion ("ghost text") color, symbol icon colors (Outline view, breadcrumbs, suggest widget), a themed breadcrumb bar (background, text, focus/active selection, and its path picker dropdown), a themed autocomplete/suggest widget (background, border, selection, and matched-text highlight), a themed hover tooltip (background, border, text, status-bar strip, and highlighted text), a themed Quick Open/Command Palette (background, title bar, focused row, section-header text), a themed right-click context menu and menu bar (background, text, border, separator, selection), a themed integrated terminal panel border and text-selection color, themed Markdown preview/walkthrough text (links, inline code, block quotes, code fences, horizontal rules), themed Source Control badges for merge conflicts, staged changes, and submodules, themed status bar error/warning/remote-indicator badges, a themed indent-guide color for the file Explorer and other tree views, a themed CodeLens text color, a themed marker-navigation widget, a themed generic editor-widget chrome (Find/Replace, Rename Symbol, Parameter Hints), a themed title-bar Command Center (the search/breadcrumb box, enabled by default), a themed sticky scroll bar (the pinned function/class scope lines at the top of the editor, enabled by default), themed keybinding chips (the key-cap labels shown in the Keyboard Shortcuts editor, Command Palette, and hover tooltips), a themed fuzzy-match highlight color for list/tree views (Explorer, Search results, Open Editors, Quick Open), a themed Quick Fix/Code Action list (the dropdown shown by the lightbulb or `Ctrl+.`), themed input validation colors (the error/warning/info background and border shown under an input box, e.g. an invalid rename or search regex), a themed Settings editor (header text, modified-setting indicator, dropdown/checkbox/text-input/number-input chrome, and the focused/hovered row highlight), themed diff-editor move-detection borders and unchanged-region shadow (the border VS Code draws around text it detects as moved rather than inserted/deleted, and the shadow around collapsed "N unchanged lines" regions), a themed hover/click highlight for status bar items (the branch indicator, language mode picker, line:column position, and notification bell), a themed editor-tab hover state (background, text, and border highlight shown when hovering any tab, in both focused and unfocused editor groups), a themed step-title color for the extension's own "Get Started" walkthrough, themed code-folding colors (the gutter's fold/unfold chevron, the collapsed-range highlight, and the "N lines" placeholder text shown after collapsing a function, class, or region), and themed shell-integration command decorations (the success/error/running marks VS Code draws in the integrated terminal's gutter next to each executed command).

- **Clay Terminal** — dark, near-black warm background
- **Clay Terminal Light** — light, warm off-white background
- **Clay Terminal High Contrast** / **Clay Terminal Light High Contrast** — accessibility-focused variants with stronger borders and higher-contrast text
- **Clay Terminal Icons** — a matching file icon theme (90+ languages/file types) plus a scoped product icon theme (chevrons, folders, git glyphs), included in this same extension (no separate install)

Pairs well with a clean monospace font like JetBrains Mono or Berkeley Mono, though that's a personal editor setting, not something this extension can install for you.

## Screenshots

| Dark | Light |
| --- | --- |
| ![Clay Terminal dark](https://raw.githubusercontent.com/MadhuS-1605/clay-terminal/main/images/dark.png) | ![Clay Terminal light](https://raw.githubusercontent.com/MadhuS-1605/clay-terminal/main/images/light.png) |

## Install (local dev)

Package and install the `.vsix` rather than symlinking — VS Code doesn't reliably resolve an icon theme's image assets through a symlinked dev extension.

```sh
npx @vscode/vsce package
```

Command Palette → **Extensions: Install from VSIX...** → select the generated file, reload VS Code, then Command Palette → **Preferences: Color Theme** to pick a color theme, **Preferences: File Icon Theme** → **Clay Terminal Icons** for the file icons, and **Preferences: Product Icon Theme** → **Clay Terminal Icons** for the UI glyphs. (None of these pickers have a default keybinding.)

A **Get Started with Clay Terminal** walkthrough (Command Palette → **Welcome: Open Walkthrough...**) also walks through all three pickers — it's the fastest way to make sure both icon themes are actually turned on, since installing the extension only applies the color theme automatically.

## Recommended settings

Optional `settings.json` tweaks that pair well with the coral accent and warm-gray palette:

```jsonc
{
  "editor.fontFamily": "'JetBrains Mono', 'Berkeley Mono', Menlo, monospace",
  "editor.fontLigatures": true,
  "editor.cursorStyle": "line",
  "editor.cursorBlinking": "solid",
  "editor.minimap.enabled": false,
  "editor.bracketPairColorization.enabled": true,
  "editor.guides.bracketPairs": true,
  "workbench.iconTheme": "clay-terminal-icons",
  "workbench.productIconTheme": "clay-terminal-product-icons"
}
```

None of this is required — the themes and icon themes work with default settings. `editor.fontLigatures` is worth turning on specifically with JetBrains Mono or Berkeley Mono, since both ship arrow/comparison ligatures (`=>`, `!=`, `>=`) — it's a no-op with fonts that don't include ligature glyphs.

## Recommended extensions

Not part of this theme, but pairs well with it — established per-language formatters/linters plus one extension that makes the theme's error/warning colors more visible:

```jsonc
// .vscode/extensions.json
{
  "recommendations": [
    "esbenp.prettier-vscode",   // Prettier — JS/TS/CSS/JSON
    "charliermarsh.ruff",       // Ruff — Python lint + format
    "golang.go",                // gofmt — Go
    "rust-lang.rust-analyzer",  // rustfmt — Rust
    "usernamehw.errorlens"      // inline error/warning highlighting
  ]
}
```

```jsonc
// settings.json
{
  "editor.formatOnSave": true,
  "[javascript][typescript][css][json]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[python]": {
    "editor.defaultFormatter": "charliermarsh.ruff"
  },
  "[go]": {
    "editor.defaultFormatter": "golang.go"
  }
}
```

[Error Lens](https://marketplace.visualstudio.com/items?itemName=usernamehw.errorlens) reads the same `editorError`/`editorWarning` colors this theme already sets, so its full-line highlight, gutter mark, and scrollbar mark inherit the theme's red/amber split automatically — no extra configuration needed.

## Shell prompt theme

Not a VS Code setting — a [Starship](https://starship.rs) prompt preset for your actual terminal (integrated or standalone), using the same coral accent and warm-gray neutrals: [`terminal/starship.toml`](https://raw.githubusercontent.com/MadhuS-1605/clay-terminal/main/terminal/starship.toml).

```sh
curl -o ~/.config/starship.toml https://raw.githubusercontent.com/MadhuS-1605/clay-terminal/main/terminal/starship.toml
```

(Merge it by hand instead if you already have a `starship.toml` you want to keep.) Not bundled in the `.vsix` — a VS Code extension can't install a shell config for you.

An [Oh My Posh](https://ohmyposh.dev) theme using the same palette is also available: [`terminal/ohmyposh.json`](https://raw.githubusercontent.com/MadhuS-1605/clay-terminal/main/terminal/ohmyposh.json).

```sh
curl -o ~/.config/ohmyposh/clay-terminal.json https://raw.githubusercontent.com/MadhuS-1605/clay-terminal/main/terminal/ohmyposh.json
oh-my-posh init pwsh --config ~/.config/ohmyposh/clay-terminal.json | Invoke-Expression  # PowerShell
# oh-my-posh init bash --config ~/.config/ohmyposh/clay-terminal.json  # bash — add to ~/.bashrc
# oh-my-posh init zsh --config ~/.config/ohmyposh/clay-terminal.json   # zsh — add to ~/.zshrc
```

Also not bundled in the `.vsix` for the same reason as the Starship preset.

A [Powerlevel10k](https://github.com/romkatv/powerlevel10k) color override is also available: [`terminal/p10k-clay-terminal.zsh`](https://raw.githubusercontent.com/MadhuS-1605/clay-terminal/main/terminal/p10k-clay-terminal.zsh). Unlike the Starship/Oh My Posh presets, this doesn't replace your `~/.p10k.zsh` (a large file generated by the `p10k configure` wizard) — it's a small snippet you source *after* it to override just the directory/git/prompt-character colors:

```sh
curl -o ~/.p10k-clay-terminal.zsh https://raw.githubusercontent.com/MadhuS-1605/clay-terminal/main/terminal/p10k-clay-terminal.zsh
echo 'source ~/.p10k-clay-terminal.zsh' >> ~/.zshrc  # add *after* the `source ~/.p10k.zsh` line
```

Also not bundled in the `.vsix` for the same reason as the other prompt presets.

## Terminal emulator color scheme

A [Windows Terminal](https://learn.microsoft.com/windows/terminal/customize-settings/color-schemes) color scheme using the same palette, generated from the dark theme's own ANSI colors: [`terminal/windows-terminal.json`](https://raw.githubusercontent.com/MadhuS-1605/clay-terminal/main/terminal/windows-terminal.json).

Paste its contents into the `schemes` array of Windows Terminal's `settings.json` (Command Palette in Windows Terminal → **Open JSON file**), then set `"colorScheme": "Clay Terminal"` on the profile you want it applied to. Not bundled in the `.vsix` for the same reason as the shell prompt presets above.

An [iTerm2](https://iterm2.com) color preset generated the same way is also available: [`terminal/clay-terminal.itermcolors`](https://raw.githubusercontent.com/MadhuS-1605/clay-terminal/main/terminal/clay-terminal.itermcolors).

```sh
curl -o ~/Downloads/clay-terminal.itermcolors https://raw.githubusercontent.com/MadhuS-1605/clay-terminal/main/terminal/clay-terminal.itermcolors
```

Then in iTerm2: **Preferences → Profiles → Colors → Color Presets... → Import...**, select the downloaded file, then choose **Clay Terminal** from the same Color Presets menu to apply it. Also not bundled in the `.vsix`.

An [Alacritty](https://alacritty.org) color scheme generated the same way is also available: [`terminal/alacritty.toml`](https://raw.githubusercontent.com/MadhuS-1605/clay-terminal/main/terminal/alacritty.toml).

```sh
curl -o ~/.config/alacritty/clay-terminal.toml https://raw.githubusercontent.com/MadhuS-1605/clay-terminal/main/terminal/alacritty.toml
```

Then add `general.import = ["~/.config/alacritty/clay-terminal.toml"]` to your `alacritty.toml` (or merge the `[colors.*]` tables by hand if you already import other files). Also not bundled in the `.vsix`.

A [Kitty](https://sw.kovidgoyal.net/kitty/) color scheme generated the same way is also available: [`terminal/kitty.conf`](https://raw.githubusercontent.com/MadhuS-1605/clay-terminal/main/terminal/kitty.conf).

```sh
curl -o ~/.config/kitty/clay-terminal.conf https://raw.githubusercontent.com/MadhuS-1605/clay-terminal/main/terminal/kitty.conf
```

Then add `include clay-terminal.conf` to your `kitty.conf`. Also not bundled in the `.vsix`.
