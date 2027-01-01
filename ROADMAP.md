# Roadmap

Current state (v0.8.28): 4 color theme variants (dark, light, hc-black,
hc-light) with semantic highlighting, bracket-pair colors, bracket-pair
guide (vertical connector) colors, a themed generic editor widget chrome
(Find/Replace, Rename Symbol, Parameter Hints), test explorer,
notification/debug/problems colors, status bar error/warning/remote-indicator
badge colors, diagnostic scrollbar/gutter marks,
quick-fix lightbulb colors, inlay hint colors, inline-suggestion ("ghost
text") color, symbol icon colors (Outline/
breadcrumbs/suggest widget), a themed breadcrumb bar (background, text,
focus/active-selection, picker dropdown), a themed autocomplete/suggest
widget (chrome: background, border, selection, matched-text highlight), a
themed hover tooltip (background, border, text, status-bar strip,
highlighted text), a themed right-click context menu/menu bar (background, text, border,
separator, selection), a themed integrated terminal panel (border,
text-selection color), a themed Quick Open/Command Palette (background,
title bar, focused row, section-header text/separator), themed Markdown
preview/walkthrough text colors
(links, inline code, block quotes, code fences, separators), themed
Source Control badges for merge conflicts/staged changes/submodules, and
unnecessary-code fading, a themed marker-navigation widget (the inline
next/previous problem popover), a 98-icon file icon theme, a scoped 8-glyph
product icon theme, a first-run "Get Started" walkthrough covering both
icon theme pickers and the color theme picker, a single palette source
(`icons/palette.py`) for the coral/warm-gray hex values shared by the
icon generator, all 4 color themes, a Starship prompt preset
(`terminal/starship.toml`), an Oh My Posh prompt theme
(`terminal/ohmyposh.json`), a Powerlevel10k color override
(`terminal/p10k-clay-terminal.zsh`), a Windows Terminal color scheme
(`terminal/windows-terminal.json`), an iTerm2 color preset
(`terminal/clay-terminal.itermcolors`), an Alacritty color scheme
(`terminal/alacritty.toml`), and a Kitty color scheme
(`terminal/kitty.conf`), all downloadable and not bundled in
the extension, and CI validation (`icons/validate_theme.py`) covering both icon themes'
references and font paths, a regression guard asserting all 16 terminal
ANSI colors stay defined in every color theme, and a palette-drift guard
asserting the coral/warm-gray colors stay present in every color theme, and
a themed indent-guide color for the file Explorer and other tree views, a
themed CodeLens text color, and a themed title-bar Command Center (the
search/breadcrumb box shown in the title bar by default), a themed
sticky scroll bar (the pinned function/class scope lines at the top of the
editor, enabled by default), themed keybinding chips (the key-cap labels
shown in the Keyboard Shortcuts editor, the Command Palette, and hover
tooltips), themed input-validation colors (the error/warning/info
background and border VS Code shows under an input box when it flags a
problem), a themed Settings editor (header text, modified-setting
indicator, dropdown/checkbox/text-input/number-input chrome, and the
focused/hovered row highlight), and themed diff-editor move-detection
borders and unchanged-region shadow, and a themed hover/click highlight for
status bar items (the branch indicator, language mode picker, line:column
position, and notification bell), and a themed step-title color
(`walkthrough.stepTitle.foreground`) for the extension's own "Get Started"
walkthrough, themed code-folding colors (the gutter's fold/unfold
chevron, the collapsed-range highlight, and the "N lines" placeholder text),
and themed shell-integration command decorations (the success/error/running
marks in the integrated terminal's gutter next to each executed command).

This file is read and updated by the automated release process (see
`.github/workflows` and the `clay-terminal-auto-release` cloud routine).
Conventions it follows, so keep them when hand-editing too:

- Items tagged **(needs go-ahead)** are intentionally not picked up
  automatically — they require new extension infrastructure (e.g. the
  extension's first activation script) or are speculative features to
  build only if a user actually asks. A human decides when those move
  forward, not the automated loop.
- Everything else is fair game for a small, additive, declarative change.
- Finished items move to **Shipped**, most recent first, instead of
  staying in the active sections — keeps this file focused on what's next.
- New ideas get added the same way they were originally: grounded in an
  actual check of the current repo state (grep/read the theme JSON,
  confirm a gap really exists), not generic theme-extension filler.

## Near-term

- **Icon theme screenshot in README** — only `images/dark.png` and
  `images/light.png` exist today, both color-theme-only. Needs an actual
  VS Code screenshot with the icon theme applied, which can't be captured
  headlessly — left for a human to grab and drop into `images/`.

## Mid-term

- **Light-tuned icon variant (needs go-ahead)** — a second icon set matched
  to the light color theme's contrast (currently one shared icon set
  across dark/light). Don't build speculatively — wait for a request.

## Long-term / optional

- **Icon theme packs (needs go-ahead)** — an opt-in colorful vs.
  monochrome file icon toggle via a second `iconThemes` entry. Only build
  if users actually ask; avoid speculative branching.
- **Visual regression testing** for theme rendering (e.g. headless VS Code
  snapshots). High effort — only worth it if rendering bugs start
  recurring in practice.

## Features beyond color/icons

The extension is currently pure declarative JSON — no `main` entry point or
`activationEvents` in `package.json`, so nothing runs extension-host code
today. That caps what's possible without adding a build step:

- **Command + status bar theme switcher (needs go-ahead)**
  (`contributes.commands` + `StatusBarItem`) — a quick command to cycle
  dark/light/hc variants. This *does* require adding a real activation
  script (the extension's first bit of runtime code), which is a bigger
  structural change than anything else in this repo — worth doing only if
  users ask for it, not speculatively.

## CLI / terminal theme support

Extends the same coral/warm-gray palette to the actual terminal, not just
VS Code's built-in terminal panel. Lives as generated config files, not as
part of the `.vsix` — a VS Code extension can't install a shell config or a
terminal emulator's preferences. All items shipped — see Shipped below.

## Language tooling integration (formatters, linters, diagnostics)

Not building formatters/linters from scratch — wiring in the established
per-language tools and making VS Code's error/warning rendering match this
theme's palette. Quick-fix lightbulb colors shipped in v0.7.13; inlay hint
colors shipped in v0.7.14. All grounded gaps in this section are now
shipped.

## Explicitly not planned

Generic "add more icons forever" churn, and new build tooling or
dependencies — everything above extends the existing Python generator +
JSON theme pattern already in the repo. The release workflow already
auto-generates GitHub Release notes from commits (`generate_release_notes:
true` in `.github/workflows/release.yml`), so no separate changelog
automation is needed.

## Shipped

### v0.8.28
- Added `terminalCommandDecoration.defaultBackground`, `.successBackground`,
  and `.errorBackground` to all 4 color theme variants — the integrated
  terminal's shell-integration command decorations (the marks VS Code draws
  in the terminal's left gutter next to each executed command, colored by
  running/success/error exit state) had no theme color at all, falling back
  to VS Code's generic defaults on this extension's own namesake surface.
  Reused each theme's existing `descriptionForeground` hex for the default/
  running mark, existing `editorGutter.addedBackground`/`terminal.ansiGreen`
  hex for the success mark, and existing `editorGutter.errorBackground`/
  `terminal.ansiRed` hex for the error mark — the same green/red reuse
  pattern already used for `testing.iconPassed`/`.iconFailed` — no new hex
  values introduced. Grounded find for this cycle: the active roadmap
  sections were all either tagged (needs go-ahead) or required a human (the
  icon-theme screenshot), so the theme JSON was checked against VS Code's
  full color-theme key set again, same as the v0.7.12-v0.8.27 cycles — a
  grep for `terminalCommandDecoration` across all 4 theme JSON files found
  zero matches, confirming a real, previously untouched gap on the
  integrated terminal panel (already themed for border/selection in
  v0.8.3), visible every time a command runs with shell integration
  enabled (VS Code's default).

### v0.8.27
- Added `editorGutter.foldingControlForeground`, `editor.foldBackground`, and
  `editor.foldPlaceholderForeground` to all 4 color theme variants — code
  folding (collapsing a function, class, or region via the gutter's
  fold/unfold chevron, `Ctrl+Shift+[`, or clicking a collapsed range) had no
  theme color at all for the gutter's fold control icon or the collapsed-
  range placeholder text, falling back to VS Code's generic defaults
  (`iconForeground` for the chevron, a flat `#808080` for the "N lines"
  placeholder text) on a surface used on essentially every working day.
  Reused each theme's existing `editorLineNumber.foreground` hex for the
  fold-control chevron (the same muted gutter-column color already sitting
  right next to it), existing `descriptionForeground` hex for the
  collapsed-range placeholder text (the same muted-text reuse pattern
  already used for `editorCodeLens.foreground` and `editorGhostText.
  foreground`), and existing `editor.selectionBackground` hex for the
  collapsed-range highlight — no new hex values introduced.
  `editor.foldBackground` was left unset in both high-contrast variants,
  matching VS Code's own built-in HC themes, which leave it `null` there
  too. Grounded find for this cycle: the active roadmap sections were all
  either tagged (needs go-ahead) or required a human (the icon-theme
  screenshot), so VS Code's actual source (`editorColorRegistry.ts` for
  `editorGutter.foldingControlForeground`, `foldingDecorations.ts` for
  `editor.foldBackground`/`.foldPlaceholderForeground`) was fetched to
  check the full folding-related color-key set — a grep for `editor.fold`
  and `editorGutter.folding` across all 4 theme JSON files found zero
  matches, confirming a real, previously untouched gap.

### v0.8.26
- Added `walkthrough.stepTitle.foreground` to all 4 color theme variants —
  the step-title text in this extension's own "Get Started with Clay
  Terminal" walkthrough (`contributes.walkthroughs`, shipped in v0.7.0) had
  no theme color at all, falling back to VS Code's generic default on a
  surface this extension itself ships and that every new install sees
  first. Reused each theme's existing top-level `foreground` hex — the same
  full-brightness reuse pattern already used for `sideBarTitle.foreground`,
  `settings.headerForeground`, and `titleBar.activeForeground` — no new hex
  values introduced. Grounded find for this cycle: the active roadmap
  sections were all either tagged (needs go-ahead) or required a human (the
  icon-theme screenshot), so VS Code's actual source
  (`gettingStartedColors.ts`) was fetched to check the full getting-started/
  walkthrough color-key set — a grep for `walkthrough` across all 4 theme
  JSON files found zero matches, confirming a real, previously untouched
  gap directly tied to this extension's own walkthrough feature (shipped in
  v0.7.0), rather than generic filler.

### v0.8.25
- Added `tab.hoverBackground`, `.hoverForeground`, `.hoverBorder`,
  `.unfocusedHoverBackground`, `.unfocusedHoverForeground`, and
  `.unfocusedHoverBorder` to all 4 color theme variants — hovering any
  editor tab had no theme color at all for its background, text, or
  highlight border, falling back to VS Code's generic defaults (no visible
  hover feedback at all for the focused-group trio) on a surface hovered
  essentially every time a tab is clicked, dragged, or closed. Reused each
  theme's existing `list.hoverBackground` hex for the fill, existing
  `tab.activeForeground` for the text, and existing `focusBorder` for the
  highlight border — the unfocused-group counterparts reuse the identical
  values, consistent with how `tab.activeBackground` is already shared
  across focus states in this theme — no new hex values introduced.
  Grounded find for this cycle: the active roadmap sections were all either
  tagged (needs go-ahead) or required a human (the icon-theme screenshot),
  so VS Code's actual source (`theme.ts`'s `TAB_HOVER_BACKGROUND`/
  `TAB_HOVER_FOREGROUND`/`TAB_HOVER_BORDER` registrations) was fetched to
  check the full `tab.*` color-key set and its defaults — a grep for
  `tab.hover`/`tab.unfocusedHover` across all 4 theme JSON files found zero
  matches, confirming a real, previously untouched gap.

### v0.8.24
- Added `statusBarItem.hoverBackground` and `statusBarItem.activeBackground`
  to all 4 color theme variants — the status bar's clickable items (branch
  indicator, language mode picker, line:column position, notification bell,
  and similar) had no theme color for their own hover/click highlight,
  falling back to VS Code's generic literal white/black semi-transparent
  overlays, with no relation to this theme's palette, on a surface touched
  on essentially every working day. Reused each theme's existing
  `list.hoverBackground` hex for the hover state and existing
  `list.activeSelectionBackground` hex for the active/click state — the
  same hover/active-row reuse pattern already used for
  `editorActionList.focusBackground` in v0.8.20 and the Settings editor's
  focused/hovered row in v0.8.22 — no new hex values introduced. Grounded
  find for this cycle: the active roadmap sections were all either tagged
  (needs go-ahead) or required a human (the icon-theme screenshot), so VS
  Code's actual source (`theme.ts`'s `STATUS_BAR_ITEM_HOVER_BACKGROUND`/
  `STATUS_BAR_ITEM_ACTIVE_BACKGROUND` registrations) was fetched to check
  the full `statusBar*`/`statusBarItem.*` color-key set and its defaults —
  a grep for `statusBarItem.hoverBackground`/`.activeBackground` across all
  4 theme JSON files found zero matches, confirming a real, previously
  untouched gap. Notably, VS Code's own built-in default for
  `statusBarItem.hoverBackground` in `hcDark` is a *solid* `Color.black`,
  which would render invisible against this theme's black HC status bar
  background — a genuine accessibility gap this fix also closes.

### v0.8.23
- Added `diffEditor.move.border`, `diffEditor.moveActive.border`, and
  `diffEditor.unchangedRegionShadow` to all 4 color theme variants — the
  diff editor's move-detection feature (the border VS Code draws around
  text it detects as moved rather than just inserted/deleted) and the
  shadow cast around collapsed "N unchanged lines" region widgets (shown
  when viewing a diff with large unchanged spans) had no theme color at
  all, falling back to VS Code's generic gray/orange/black defaults on a
  surface used every time a git diff or PR review is opened. Reused each
  theme's existing `descriptionForeground` hex for the resting move border
  (a muted neutral, matching VS Code's own default being a plain gray
  distinct from the insert/delete accents), existing `editorWarning.
  foreground` (amber) for the active/hovered move border (matching VS
  Code's own default being an orange highlight, already an accent
  distinct from the green/red insert/delete colors), and existing
  `widget.shadow` for the unchanged-region shadow — the same shadow reuse
  pattern already used for `editorStickyScroll.shadow` in v0.8.17 — no new
  hex values introduced. Grounded find for this cycle: the active roadmap
  sections were all either tagged (needs go-ahead) or required a human
  (the icon-theme screenshot), so VS Code's actual source
  (`registrations.contribution.ts` in the diff editor widget) was fetched
  to check for diff-editor color ids beyond the already-themed
  insert/delete/border/diagonalFill set — a grep for `diffEditor.move`/
  `unchangedRegionShadow` across all 4 theme JSON files found zero
  matches, confirming a real, previously untouched gap. Also backfilled
  the README's feature-summary sentence with the `settings.*` (v0.8.22)
  mention it had been missing since that release shipped.

### v0.8.22
- Added `settings.headerForeground`, `.modifiedItemIndicator`, `.headerBorder`,
  `.sashBorder`, `.dropdownBackground`, `.dropdownForeground`, `.dropdownBorder`,
  `.dropdownListBorder`, `.checkboxBackground`, `.checkboxForeground`,
  `.checkboxBorder`, `.textInputBackground`, `.textInputForeground`,
  `.textInputBorder`, `.numberInputBackground`, `.numberInputForeground`,
  `.numberInputBorder`, and `.focusedRowBorder` to all 4 color theme variants
  (plus `.focusedRowBackground` and `.rowHoverBackground` in the dark/light
  variants, matching VS Code's own precedent of leaving those two `null` in
  HC themes) — the Settings editor (opened via the gear icon, `Ctrl+,`, or
  searching any setting) had no theme color at all for its header, dropdowns,
  checkboxes, text/number inputs, modified-setting indicator, or row
  highlighting, a surface opened on essentially every VS Code setup pass.
  Reused each theme's existing `dropdown.background`/`.border` for the
  dropdown chrome, existing `input.background`/`.foreground`/`.border` for
  checkbox/text-input/number-input chrome (VS Code's own default fallback
  chain for `settings.checkbox*` already resolves this way), existing
  top-level `foreground` for header text, existing `button.background`
  (coral) for the modified-setting indicator, existing `panel.border` for
  the header/sash borders, existing `editorWidget.border` for the dropdown
  list border, existing `focusBorder` for the focused-row border, and
  existing `list.activeSelectionBackground`/`.hoverBackground` for the
  focused/hovered row fill — no new hex values introduced. Grounded find for
  this cycle: the active roadmap sections were all either tagged (needs
  go-ahead) or required a human (the icon-theme screenshot), so VS Code's
  actual source (`settingsEditorColorRegistry.ts`) was fetched to check the
  full `settings.*` color-key set and its default fallbacks, same approach
  as the v0.8.9/v0.8.16/v0.8.19 cycles — a grep for `"settings\.` across all
  4 theme JSON files found zero matches, confirming a real, previously
  untouched gap on a surface used every time a setting is changed.
  `settings.settingsHeaderHoverForeground` was left unset, matching the
  precedent of skipping optional translucent-derivative sub-properties
  (e.g. `editorGhostText.border` in v0.8.5).

### v0.8.21
- Added `inputValidation.errorBackground`, `.errorBorder`, `.warningBackground`,
  `.warningBorder`, `.infoBackground`, and `.infoBorder` to all 4 color theme
  variants — the background/border VS Code shows under an input box when it
  flags a problem (an invalid rename or file name, an invalid regex in
  Find/Replace, a bad Quick Input value) had no theme color at all, falling
  back to VS Code's generic blue/amber/red. Reused each theme's existing
  `editorError.foreground`/`editorWarning.foreground`/`editorInfo.foreground`
  hex for the solid border (same reuse pattern as
  `editorMarkerNavigationError/Warning/Info.background`) and the same hex
  plus a `33` alpha for the translucent background (same convention as
  `editorInlayHint.background`/`editorBracketPairGuide.background1-6`) — no
  new hex values introduced. The two high-contrast variants also set
  `inputValidation.*Foreground` explicitly to the theme's own top-level
  `foreground`, mirroring VS Code's own HC default. Grounded find for this
  cycle: the active roadmap sections were all either tagged (needs
  go-ahead) or required a human (the icon-theme screenshot), so VS Code's
  actual source (`inputColors.ts`) was fetched to check the full
  `inputValidation.*` color-key set and its defaults — a grep for
  `inputValidation` across all 4 theme JSON files found zero matches,
  confirming a real, previously untouched gap.

### v0.8.20
- Added `editorActionList.background`, `.foreground`, `.focusBackground`, and
  `.focusForeground` to all 4 color theme variants — the Quick Fix/Code
  Action dropdown list (shown by clicking the already-themed lightbulb icon,
  or pressing `Ctrl+.`/`Cmd+.`) had no theme color for its own list chrome,
  falling back to VS Code's generic defaults on a surface used every time a
  code action or refactoring is picked. Reused each theme's existing
  `editorWidget.background`/`.foreground` (added in v0.8.15) for the list's
  own chrome and existing `list.activeSelectionBackground`/`.foreground` for
  the focused action row — no new hex values introduced. Grounded find for
  this cycle: the active roadmap sections were all either tagged (needs
  go-ahead) or required a human (the icon-theme screenshot), so VS Code's
  actual source (`listColors.ts`) was fetched to check the full color-key
  set again, same as the v0.8.16/v0.8.19 cycles — `editorActionList.*` is a
  real, documented VS Code color id distinct from the already-themed
  `editorLightBulb`/`editorLightBulbAutoFix` (icon only, shipped in
  v0.7.13) and `editorWidget` (generic chrome, shipped in v0.8.15), and a
  grep for `editorActionList` across all 4 theme JSON files found zero
  matches, confirming a real, previously untouched gap.

### v0.8.19
- Added `list.highlightForeground` and `list.focusHighlightForeground` to
  all 4 color theme variants — the fuzzy-match highlight color for list/tree
  based views (the Explorer's filter-as-you-type, Search results, Open
  Editors, Quick Open's result list, and the breadcrumb picker dropdown) had
  no theme color at all, falling back to VS Code's generic blue (`#2AAAFF`
  dark / `#0066BF` light) on a surface used every time a file is fuzzy-
  filtered in the Explorer or opened via Quick Open — one of the most
  frequent interactions in the editor, and one where the clashing blue stood
  out against the rest of the coral/warm-gray palette. Reused each theme's
  existing `button.background` coral hex for both keys — the same
  full-opacity reuse pattern already used for `editorSuggestWidget.
  highlightForeground`/`.focusHighlightForeground` in v0.8.2 and
  `editorHoverWidget.highlightForeground` in v0.8.9, which theme the
  equivalent matched-text highlight for the autocomplete widget and hover
  tooltip respectively — no new hex values introduced. In both high-contrast
  variants, `list.focusOutline` was already set to the same coral hex
  (matching its `focusBorder` fallback, per the explicit-even-when-matching-
  default convention used elsewhere in HC for accessibility auditing), so
  these two new keys follow that same precedent there. Grounded find for
  this cycle: the active roadmap sections were all either tagged (needs
  go-ahead) or required a human (the icon-theme screenshot), so VS Code's
  actual source (`listColors.ts`) was fetched to check the full `list.*`
  color-key set and its default fallbacks, rather than just grepping the
  theme JSON as in past cycles — confirming `list.highlightForeground`/
  `.focusHighlightForeground` fall back to a generic blue with no relation
  to this theme's palette, and that a grep for both keys across all 4 theme
  JSON files found zero matches, a real, previously untouched gap.

### v0.8.18
- Added `keybindingLabel.background`, `.foreground`, `.border`, and
  `.bottomBorder` to all 4 color theme variants — the key-cap chip styling
  used by the Keyboard Shortcuts editor's Keybinding column, the Command
  Palette's shortcut hints next to each command, and hover tooltips that
  render `<kbd>`-style keybindings had no theme color at all, falling back
  to VS Code's generic defaults on a surface shown next to essentially
  every command in the Command Palette. Reused each theme's existing
  `editorLineNumber.foreground` hex plus a `33` alpha (the same translucent-
  chip convention already used for `editorInlayHint.background` and
  `editorBracketPairGuide.background1-6`) for the chip's own background,
  existing top-level `foreground` for its text, existing `dropdown.border`
  (identical to `editorWidget.border` in every variant) for the chip's
  border, and existing `panel.border` for the bottom edge that gives the
  chip its slight 3D key-cap depth — no new hex values introduced. In both
  high-contrast variants `panel.border` and `dropdown.border` already share
  the same hex, so the border and bottom-border collapse to one flat color
  there, consistent with how those two variants already reuse a single
  border color across most other widgets. Grounded find for this cycle:
  the active roadmap sections were all either tagged (needs go-ahead) or
  required a human (the icon-theme screenshot), so the theme JSON was
  checked against VS Code's full color-theme key set again, same as the
  v0.7.12-v0.8.17 cycles — a grep for `keybindingLabel` across all 4 theme
  JSON files found zero matches, confirming a real, previously untouched
  gap on a surface visible every time the Command Palette is opened.

### v0.8.17
- Added `editorStickyScroll.background`, `editorStickyScroll.border`,
  `editorStickyScroll.shadow`, and `editorStickyScrollHover.background` to
  all 4 color theme variants — sticky scroll (the pinned function/class/
  block scope lines shown at the top of the editor, on by default since VS
  Code 1.81) had no theme color at all, falling back to VS Code's generic
  defaults on a surface visible on essentially every working day in any
  file with nested scopes. Reused each theme's existing `editor.background`
  for the pinned lines' own background (the same reuse pattern already
  used for `breadcrumb.background` in v0.8.7, since both are bars pinned to
  the top of the editor rather than floating widgets), existing
  `editorGroupHeader.tabsBorder` for the separating border beneath the
  pinned lines (same hex already reused for the quick-input section
  separator in v0.8.6), existing `widget.shadow` for the shadow cast on
  content scrolling underneath, and existing `list.hoverBackground` for the
  hovered-line fill — no new hex values introduced. Grounded find for this
  cycle: the active roadmap sections were all either tagged (needs
  go-ahead) or required a human (the icon-theme screenshot), so the theme
  JSON was checked against VS Code's full color-theme key set again, same
  as the v0.7.12-v0.8.16 cycles — a grep for `stickyscroll`
  (case-insensitive) across all 4 theme JSON files found zero matches,
  confirming a real, previously untouched gap.

### v0.8.16
- Added `commandCenter.foreground`, `.activeForeground`, `.background`,
  `.activeBackground`, `.border`, `.activeBorder`, and `.inactiveBorder` to
  all 4 color theme variants — the title-bar Command Center (the
  search/breadcrumb box shown in the title bar, enabled by default since
  VS Code 1.76) had no theme color at all, falling back to VS Code's
  generic defaults on a surface visible on essentially every working day.
  Reused each theme's existing `dropdown.background`/`.border` for the
  widget's own chrome (the same full-opacity reuse pattern already used
  for `quickInput`/`menu`/`editorSuggestWidget`/`breadcrumbPicker`),
  existing `titleBar.activeForeground` for its default text/icon color
  (already identical to top-level `foreground` in every variant, since the
  title bar already renders at full brightness), existing
  `list.hoverBackground` for the hover/active-state fill, existing
  `focusBorder` for the hover/active-state border, and existing
  `titleBar.border` for the inactive-window border — no new hex values
  introduced. Grounded find for this cycle: the active roadmap sections
  were all either tagged (needs go-ahead) or required a human (the
  icon-theme screenshot), so VS Code's actual source was checked instead of
  just the theme JSON — fetching `titlebarpart.css` from VS Code's GitHub
  repo confirmed the exact `--vscode-commandCenter-*` custom-property names
  it consumes, and a grep for `commandCenter` across all 4 theme JSON files
  found zero matches, confirming a real, previously untouched gap. Also
  backfilled the README's feature-summary sentence with the `editorWidget`
  (v0.8.15) and `editorMarkerNavigation` (v0.8.14) mentions it had been
  missing since those releases shipped.

### v0.8.15
- Added `editorWidget.background`, `.foreground`, and `.border` to all 4
  color theme variants — the generic editor-widget chrome used by
  Find/Replace, Rename Symbol, Parameter Hints, and other inline editor
  overlays had no theme color at all, falling back to VS Code's generic
  defaults on a surface opened essentially every time a file is searched
  (`Ctrl+F`) or a symbol is renamed (`F2`). Reused each theme's existing
  `editorHoverWidget.background`/`.border` hex (itself `dropdown.background`/
  `.border`) for the widget's own chrome, and existing top-level `foreground`
  for its text — the same full-opacity reuse pattern already used for the
  `editorHoverWidget`/`quickInput`/`menu` work in v0.8.9/v0.8.6/v0.8.8 — no
  new hex values introduced. `editorWidget.resizeBorder` was left unset,
  matching the precedent of leaving optional, rarely-rendered sub-properties
  unset (e.g. `editorGhostText.border` in v0.8.5), since it's only used by a
  widget that opts into a resize handle. Grounded find for this cycle: the
  active roadmap sections were all either tagged (needs go-ahead) or
  required a human (the icon-theme screenshot), so the theme JSON was
  checked against VS Code's full color-theme key set again, same as the
  v0.7.12-v0.8.14 cycles — a grep for `editorWidget` across all 4 theme JSON
  files found zero matches, confirming a real, previously untouched gap
  distinct from the already-themed `editorHoverWidget` (hover tooltips only)
  and `editorSuggestWidget` (autocomplete only).

### v0.8.14
- Added `editorMarkerNavigation.background`, `editorMarkerNavigationError.background`,
  `editorMarkerNavigationWarning.background`, and `editorMarkerNavigationInfo.background`
  to all 4 color theme variants — the marker navigation widget (the inline
  popover shown when pressing F8/Shift+F8 or clicking a squiggle's "Go to
  Next/Previous Problem" arrows) had no theme color at all, falling back to
  VS Code's generic defaults on a surface used every time a diagnostic is
  navigated inline. Reused each theme's existing `editor.background` for the
  widget's own chrome and existing `editorError.foreground`/
  `editorWarning.foreground`/`editorInfo.foreground` for the three severity
  accents — the same full-opacity reuse pattern already used for
  `editorGutter.errorBackground`/`.warningBackground` since v0.6.1 — no new
  hex values introduced. Grounded find for this cycle: the active roadmap
  sections were all either tagged (needs go-ahead) or required a human (the
  icon-theme screenshot), so the theme JSON was checked against VS Code's
  full color-theme key set again, same as the v0.7.12-v0.8.13 cycles — a
  grep for `markerNavigation` across all 4 theme JSON files found zero
  matches, confirming a real, previously untouched gap directly adjacent to
  the existing error/warning/info diagnostic work.

### v0.8.13
- Added `editorCodeLens.foreground` to all 4 color theme variants — CodeLens
  text (the "N references", test-run, and Git Blame-style annotations shown
  above functions/classes by the built-in reference provider, the already-
  themed test explorer, and common extensions) had no theme color at all,
  falling back to VS Code's generic default. Reused each theme's existing
  `descriptionForeground` hex — the same muted-text value already reused for
  `editorGhostText.foreground` and `editorInlayHint.foreground` — no new hex
  values introduced. Grounded find for this cycle: the active roadmap
  sections were all either tagged (needs go-ahead) or required a human (the
  icon-theme screenshot), so the theme JSON was checked against VS Code's
  full color-theme key set again, same as the v0.7.12-v0.8.12 cycles — a
  grep for `codelens` (case-insensitive) across all 4 theme JSON files found
  zero matches, confirming a real, previously untouched gap on a surface
  (CodeLens annotations) visible on essentially every working day.

### v0.8.12
- Added `editorBracketPairGuide.background1`-`.background6` and
  `.activeBackground1`-`.activeBackground6` to all 4 color theme variants —
  the vertical bracket-pair guide lines (`editor.guides.bracketPairs`,
  already enabled by this extension's own recommended settings alongside
  `bracketPairColorization.enabled`) had no theme color at all, so the
  connector lines rendered invisible even though the bracket characters
  themselves are colorized via `editorBracketHighlight.foreground1-6`.
  Reused each theme's existing `editorBracketHighlight.foreground1-6` hex
  values for both: a `33` alpha (~20%, matching the existing
  `editorInlayHint.background` convention) for the resting
  `background1-6` so the guides stay subtle, and the solid hex for
  `activeBackground1-6` so the guide enclosing the cursor's current
  bracket pair reads clearly — no new hex values introduced. Grounded
  find for this cycle: the active roadmap sections were all either tagged
  (needs go-ahead) or required a human (the icon-theme screenshot), so the
  theme JSON was checked against VS Code's full color-theme key set
  again, same as the v0.7.12-v0.8.11 cycles — a grep for
  `editorBracketPairGuide` across all 4 theme JSON files found zero
  matches, confirming a real, previously untouched gap directly adjacent
  to the existing `editorBracketHighlight` work.

### v0.8.11
- Added `tree.indentGuidesStroke` to all 4 color theme variants — the
  Explorer file tree (and other tree-based views) had no theme color for
  its indent guides, falling back to VS Code's generic default even though
  the editor's own indent guides have been themed since early releases.
  Reused each theme's existing `editorIndentGuide.background1` hex — no new
  hex values introduced. Grounded find for this cycle: the active roadmap
  sections were all either tagged (needs go-ahead) or required a human (the
  icon-theme screenshot), so the theme JSON was checked against VS Code's
  full color-theme key set again, same as the v0.7.12-v0.8.10 cycles — a
  grep for `indentGuidesStroke` across all 4 theme JSON files found zero
  matches, confirming a real, previously untouched gap on a surface (the
  file Explorer) visible on essentially every working day.

### v0.8.10
- Added `statusBarItem.errorBackground`, `.errorForeground`, `.warningBackground`,
  `.warningForeground`, `.remoteBackground`, and `.remoteForeground` to all 4
  color theme variants — the status-bar badges for the editor's error/warning
  counts and the remote-connection indicator (Remote-SSH/WSL/Containers/
  Codespaces) had no theme color at all, a surface visible on essentially
  every working day. Reused each theme's existing `editorError.foreground`/
  `editorWarning.foreground` for the error/warning fills and existing
  `badge.background`/`.foreground` for the remote-indicator fill — no new hex
  values introduced. For the badge text color, WCAG contrast ratios were
  computed across all 4 themes for the two available text colors
  (`foreground` vs. `statusBar.debuggingForeground`); `statusBar.
  debuggingForeground` won in every case but one and was dramatically better
  in the high-contrast variants (as low as 1.83:1 with plain `foreground` vs.
  11.45:1 with `debuggingForeground`), so both badge foregrounds reuse it
  instead. Grounded find for this cycle: the active roadmap sections were all
  either tagged (needs go-ahead) or required a human (the icon-theme
  screenshot), so the theme JSON was checked against VS Code's full
  color-theme key set again, same as the v0.7.12-v0.8.9 cycles — a grep for
  `statusBarItem` across all 4 theme JSON files found zero matches,
  confirming a real, previously untouched gap.

### v0.8.9
- Added `editorHoverWidget.background`, `.border`, `.foreground`,
  `.statusBarBackground`, and `.highlightForeground` to all 4 color theme
  variants — the hover tooltip shown when hovering a symbol for type info,
  docs, or a diagnostic message had no theme color at all, one of the most
  frequently seen UI surfaces during everyday coding. Reused each theme's
  existing `dropdown.background`/`.border` for the tooltip's own chrome
  (same pattern as the `editorSuggestWidget`/`quickInput`/`menu` work in
  v0.8.2/v0.8.6/v0.8.8), existing top-level `foreground` for its text,
  existing `statusBar.background` for the small status-bar strip at the
  bottom of multi-part hovers, and existing `button.background` (coral)
  for highlighted text — no new hex values introduced. Grounded find for
  this cycle: the active roadmap sections were all either tagged (needs
  go-ahead) or required a human (the icon-theme screenshot), so the theme
  JSON was checked against VS Code's full color-theme key set again, same
  as the v0.7.12-v0.8.8 cycles — a grep for `hoverWidget`/
  `editorHoverWidget` across all 4 theme JSON files found zero matches,
  confirming a real, previously untouched gap on a highly visible surface.

### v0.8.8
- Added `menu.background`, `.foreground`, `.border`, `.separatorBackground`,
  `.selectionBackground`, and `.selectionForeground` to all 4 color theme
  variants — the right-click context menu and the File/Edit/View menu bar
  had no theme color at all, one of the most frequently used UI surfaces in
  the editor. Reused each theme's existing `dropdown.background`/`.border`
  for the menu's own chrome (same pattern as the `quickInput`/
  `editorSuggestWidget` work in v0.8.2/v0.8.6), existing top-level
  `foreground` for its text, existing `dropdown.border` again for the
  separator line between menu groups, and existing `list.
  activeSelectionBackground`/`.activeSelectionForeground` for the
  hovered/selected item — no new hex values introduced.
  `menu.selectionBorder` was left unset, matching VS Code's own built-in
  themes, since it isn't needed for the selected item to read clearly.
  Grounded find for this cycle: the active roadmap sections were all either
  tagged (needs go-ahead) or required a human (the icon-theme screenshot),
  so the theme JSON was checked against VS Code's full color-theme key set
  again, same as the v0.7.12-v0.8.7 cycles — a grep for `"menu\.` across
  all 4 theme JSON files found zero matches, confirming a real,
  previously untouched gap on a highly visible surface.

### v0.8.7
- Added `breadcrumb.background`, `.foreground`, `.focusForeground`,
  `.activeSelectionForeground`, and `breadcrumbPicker.background` to all 4
  color theme variants — the breadcrumb bar at the top of the editor
  (file-path navigation, on by default) had no theme color for its own
  background/text, only for the symbol-kind icons inside it (shipped in
  v0.8.0). Reused each theme's existing `editor.background` for the bar,
  existing `descriptionForeground` for the muted path text, existing
  top-level `foreground` for the focused/active segment, and existing
  `dropdown.background` for the picker dropdown — no new hex values
  introduced. Grounded find for this cycle: the active roadmap sections
  were all either tagged (needs go-ahead) or required a human (the
  icon-theme screenshot), so the theme JSON was checked against VS Code's
  full color-theme key set again, same as the v0.7.12-v0.8.6 cycles — a
  grep for `breadcrumb` across all 4 theme JSON files found zero matches,
  confirming a real, previously untouched gap directly adjacent to the
  v0.8.0 symbolIcon work (the bar's icons were themed, the bar itself
  wasn't).

### v0.8.6
- Added `quickInput.background`, `.foreground`, `quickInputTitle.background`,
  `quickInputList.focusBackground`, `.focusForeground`, `.focusIconForeground`,
  `pickerGroup.foreground`, and `pickerGroup.border` to all 4 color theme
  variants — the Quick Open / Command Palette widget (`Ctrl+P`/`Cmd+P`,
  `Ctrl+Shift+P`) had no theme color at all, one of the most frequently used
  UI surfaces in the editor. Reused each theme's existing `dropdown.background`/
  `foreground` for the picker's own chrome (same pattern as the
  `editorSuggestWidget` work in v0.8.2), existing `editorGroupHeader.
  tabsBackground` for the title bar, existing `list.focusBackground`/
  `.activeSelectionForeground` for the focused row, and existing
  `descriptionForeground`/`editorGroupHeader.tabsBorder` for the
  "recently opened" section-header text/separator — no new hex values
  introduced. Grounded find for this cycle: the active roadmap sections
  were all either tagged (needs go-ahead) or required a human (the
  icon-theme screenshot), so the theme JSON was checked against VS Code's
  full color-theme key set again, same as the v0.7.12-v0.8.5 cycles — a
  grep for `quickInput`/`pickerGroup` across all 4 theme JSON files found
  zero matches, confirming a real, previously untouched gap on a highly
  visible surface.

### v0.8.5
- Added `editorGhostText.foreground` to all 4 color theme variants — the
  inline-suggestion "ghost text" shown by Copilot/IntelliCode and VS Code's
  own built-in word-based suggestions had no theme color, falling back to a
  generic muted default. Reused each theme's existing `descriptionForeground`/
  `editorInlayHint.foreground` hex (the same muted hint color already used
  for inlay hints) — no new hex values introduced. `editorGhostText.border`
  was left unset (not needed for legibility, and VS Code's own built-in
  themes don't set it either) and `editorGhostText.background` was skipped
  since it's a deprecated color ID. Grounded find for this cycle: the active
  roadmap sections were all either tagged (needs go-ahead) or required a
  human (the icon-theme screenshot), so the theme JSON was checked against
  VS Code's full color-theme key set again, same as the v0.7.12-v0.8.4
  cycles — `grep -ic ghostText` across all 4 theme JSON files found zero
  matches, confirming a real, previously untouched gap.

### v0.8.4
- Added `gitDecoration.conflictingResourceForeground`, `.stageModifiedResourceForeground`,
  `.stageDeletedResourceForeground`, and `.submoduleResourceForeground` to all 4
  color theme variants — the Source Control view (and the matching file-explorer
  badges) had no theme color for merge conflicts, staged changes, or submodules,
  4 of the 9 real `gitDecoration.*` color IDs. Reused each theme's existing
  `editorError.foreground` (same hex already used for `gitDecoration.
  deletedResourceForeground`) for conflicting resources, the existing
  `modifiedResourceForeground`/`deletedResourceForeground` hexes for their staged
  counterparts, and existing `descriptionForeground` for submodules — no new hex
  values introduced. Grounded find for this cycle: the active roadmap sections
  were all either tagged (needs go-ahead) or required a human (the icon-theme
  screenshot), so the theme JSON was checked against VS Code's full
  color-theme key set again, same as the v0.7.12-v0.8.3 cycles — a grep for
  `conflictingResourceForeground`/`stageModifiedResourceForeground`/
  `stageDeletedResourceForeground`/`submoduleResourceForeground` across all 4
  theme JSON files found zero matches, confirming a real, previously untouched
  gap directly adjacent to the other 5 already-set `gitDecoration.*` keys.

### v0.8.3
- Added `terminal.border` and `terminal.selectionBackground` to all 4 color
  theme variants — the integrated terminal panel (this extension's own
  namesake surface) had no border or selection color set, falling back to
  VS Code's generic defaults instead of the coral/warm-gray palette. Reused
  each theme's existing `panel.border` for the terminal border and existing
  `editor.selectionBackground` for the terminal selection — no new hex
  values introduced. Grounded find for this cycle: the active roadmap
  sections were all either tagged (needs go-ahead) or required a human (the
  icon-theme screenshot), so the theme JSON was checked against VS Code's
  full color-theme key set again, same as the v0.7.12-v0.8.2 cycles —
  `grep -o "\"terminal[^\"]*\""` across the theme JSON showed only
  `terminal.background`/`.foreground`, the 16 ANSI colors, and
  `terminalCursor.foreground` set, confirming `terminal.border` and
  `terminal.selectionBackground` (both real VS Code terminal color IDs)
  were untouched gaps.

### v0.8.2
- Added `editorSuggestWidget.*` (background, border, foreground,
  selectedBackground, selectedForeground, selectedIconForeground,
  highlightForeground, focusHighlightForeground) to all 4 color theme
  variants — the autocomplete/IntelliSense popup's own chrome, as opposed
  to the symbol-kind icon colors inside it added in v0.8.0. Reused each
  theme's existing `dropdown.background`/`.border`, `foreground`,
  `list.activeSelectionBackground`/`.activeSelectionForeground`, and
  `button.background` (coral) for the matched-character highlight — no new
  hex values introduced. Grounded find for this cycle: the active roadmap
  sections were all either tagged (needs go-ahead) or required a human
  (the icon-theme screenshot), so the theme JSON was checked against VS
  Code's full color-theme key set again, same as the v0.7.12-v0.8.1
  cycles — `grep -ri editorSuggestWidget` across all 4 theme JSON files
  found zero matches, a gap directly adjacent to the v0.8.0 symbolIcon
  work (the widget's icons were themed, its own chrome wasn't).

### v0.8.1
- Added `textLink.foreground`, `textLink.activeForeground`,
  `textPreformat.foreground`, `textBlockQuote.background`,
  `textBlockQuote.border`, `textCodeBlock.background`, and
  `textSeparator.foreground` (Markdown preview and walkthrough text colors —
  links, inline code, block quotes, code fences, horizontal rules) to all 4
  color theme variants. Reused each theme's existing `button.background`/
  `button.hoverBackground` for the link pair, `symbolIcon.stringForeground`
  for inline code, `editorIndentGuide.background1` for blockquote/code-fence
  backgrounds, `button.background` again for the blockquote border, and
  `editorRuler.foreground` for the separator — no new hex values introduced.
  Grounded find for this cycle: the active roadmap sections were all either
  tagged (needs go-ahead) or required a human (the icon-theme screenshot),
  so the theme JSON was checked against VS Code's full color-theme key set
  again, same as the v0.7.12-v0.8.0 cycles — a grep for `textLink`/
  `textPreformat`/`textBlockQuote`/`textCodeBlock`/`textSeparator` across all
  4 theme JSON files found zero matches. These colors are directly visible
  given the extension's own walkthrough (shipped in v0.7.0) renders Markdown
  content through them.

### v0.8.0
- Added `symbolIcon.*` colors (20 keys: class/interface/struct/enumerator/
  enumeratorMember/function/method/constructor/namespace/module/package/
  typeParameter/variable/constant/property/field/keyword/operator/string/
  number) to all 4 color theme variants — these color the symbol-kind icons
  in the Outline view, breadcrumbs, and the suggest/autocomplete widget.
  Each key reuses that theme's existing semantic-token color for the
  matching construct, grouping related kinds onto their nearest semantic
  cousin (struct/enumerator → the theme's type color, module/package → its
  namespace color) — no new hex values introduced. Grounded find for this
  cycle: the active roadmap sections were all either tagged (needs
  go-ahead) or required a human (the icon-theme screenshot), so the theme
  JSON was checked against VS Code's full color-theme key set again, same
  as the v0.7.12-v0.7.14 cycles — `grep -ic symbolIcon` across all 4 theme
  JSON files found zero matches. Kinds without a clean existing semantic
  match (array, boolean, color, event, file, folder, key, null, object,
  reference, snippet, text, unit) were left unset rather than inventing new
  design decisions for them — a future cycle can revisit if a clear mapping
  emerges.

### v0.7.14
- Added `editorInlayHint.foreground`, `editorInlayHint.background`,
  `editorInlayHint.typeForeground`, and `editorInlayHint.parameterForeground`
  (the inlay hints TS/Python/Rust-analyzer show inline for inferred types and
  parameter names) to all 4 color theme variants. Reused each theme's
  existing muted foreground (`descriptionForeground`'s hex) for the general
  hint text, its existing type/class semantic color for `typeForeground`,
  and its existing parameter semantic color for `parameterForeground`, with
  a translucent badge background built from the theme's own
  `editorLineNumber.foreground` hex plus alpha — no new hex values
  introduced. Grounded find for this cycle: the "Language tooling
  integration" section explicitly flagged `editorInlayHint.*` as a real,
  checked-for gap (confirmed via `grep -i inlayHint` across all 4 theme
  JSON files, which found none) left over from the v0.7.13 cycle, and it
  wasn't tagged (needs go-ahead).

### v0.7.13
- Added `editorLightBulb.foreground` and `editorLightBulbAutoFix.foreground`
  (the quick-fix lightbulb icon shown when a linter/formatter/language
  server offers a code action) to all 4 color theme variants, reusing each
  theme's existing `editorWarning.foreground`/`editorInfo.foreground`
  values respectively, matching VS Code's own default semantic split
  (plain suggestion vs. auto-fixable) without introducing new hex values.
  Grounded find for this cycle: the near-term and mid/long-term roadmap
  items were all either tagged (needs go-ahead) or required a human (the
  icon-theme screenshot), so the theme JSON was checked against VS Code's
  full color-theme key set again — these two keys were a real gap directly
  under the previously-empty "Language tooling integration" section.

### v0.7.12
- Added `editorOverviewRuler.infoForeground` (scrollbar mark for info-level
  diagnostics) to all 4 color theme variants, matching each theme's existing
  `editorInfo.foreground`. Grounded find for this cycle: the near-term and
  mid/long-term roadmap items were all either tagged (needs go-ahead) or
  required a human (the icon-theme screenshot), so the repo's own color
  theme JSON was checked against VS Code's actual theme-color set instead.
  The v0.6.1 "diagnostic color polish" pass added `editorOverviewRuler.
  errorForeground`/`.warningForeground` (mirroring `editorError.foreground`/
  `editorWarning.foreground`) but missed the info-level counterpart, even
  though `editorInfo.foreground` itself was already set — confirmed via
  VS Code's source that `editorOverviewRuler.infoForeground` is a real,
  documented color id and that no gutter equivalent exists for info
  (`editorGutter.infoBackground` isn't a real VS Code color, unlike the
  error/warning gutter colors), so gutter marks are correctly left as-is.

### v0.7.11
- Shipped the ligature-font-friendly half of the "Extension pack
  recommendation" item: added `editor.fontLigatures: true` to the README's
  "Recommended settings" snippet, with a note that JetBrains Mono/Berkeley
  Mono (already recommended there) ship ligature glyphs for `=>`, `!=`,
  `>=` and similar. The `.vscode/extensions.json` half of that item was
  already covered by the "Recommended extensions" section added in v0.7.2,
  so the roadmap item is now fully shipped. Doc/config only, no code.

### v0.7.10
- Added a Powerlevel10k color override (`terminal/p10k-clay-terminal.zsh`),
  generated by `icons/generate_p10k.py` from the shared `icons/palette.py`
  coral/warm-gray values. Unlike the other prompt/terminal generators, this
  doesn't produce a full replacement config — Powerlevel10k's own
  `~/.p10k.zsh` is a large file from its `p10k configure` wizard — so it's a
  small snippet meant to be sourced *after* it, overriding just the
  directory/git/prompt-character colors (`POWERLEVEL9K_DIR_FOREGROUND`,
  `POWERLEVEL9K_VCS_*_FOREGROUND`, `POWERLEVEL9K_PROMPT_CHAR_*_FOREGROUND`).
  Downloadable from the README, excluded from the `.vsix` via
  `.vscodeignore`. Last format under the "CLI / terminal theme support"
  roadmap item, after Starship in v0.7.3 and Oh My Posh in v0.7.5 — that
  roadmap item is now fully shipped.

### v0.7.9
- Added a Kitty color scheme (`terminal/kitty.conf`), generated by
  `icons/generate_kitty.py` directly from the dark theme's own
  `terminal.ansi*` colors (no duplicated hex values). Fourth and final
  format under the "Terminal emulator color schemes" roadmap item, after
  Windows Terminal in v0.7.6, iTerm2 in v0.7.7, and Alacritty in v0.7.8 —
  downloadable from the README, excluded from the `.vsix` via
  `.vscodeignore`. That roadmap item is now fully shipped.

### v0.7.8
- Added an Alacritty color scheme (`terminal/alacritty.toml`), generated by
  `icons/generate_alacritty.py` directly from the dark theme's own
  `terminal.ansi*` colors (no duplicated hex values). Third format under
  the "Terminal emulator color schemes" roadmap item, after Windows
  Terminal in v0.7.6 and iTerm2 in v0.7.7 — downloadable from the README,
  excluded from the `.vsix` via `.vscodeignore`. Kitty format remains for
  a later cycle.

### v0.7.7
- Added an iTerm2 color preset (`terminal/clay-terminal.itermcolors`),
  generated by `icons/generate_itermcolors.py` directly from the dark
  theme's own `terminal.ansi*` colors (no duplicated hex values), using
  Python's `plistlib` to write a valid iTerm2 property list. Second format
  under the "Terminal emulator color schemes" roadmap item, after Windows
  Terminal in v0.7.6 — downloadable from the README, excluded from the
  `.vsix` via `.vscodeignore`. Alacritty and Kitty formats remain for a
  later cycle.

### v0.7.6
- Added a Windows Terminal color scheme (`terminal/windows-terminal.json`),
  generated by `icons/generate_windows_terminal.py` directly from the dark
  theme's own `terminal.ansi*` colors (no duplicated hex values). First
  format under the "Terminal emulator color schemes" roadmap item —
  downloadable from the README, excluded from the `.vsix` via
  `.vscodeignore`. iTerm2 and Alacritty/Kitty formats remain for a later
  cycle.

### v0.7.5
- Added an Oh My Posh (https://ohmyposh.dev) prompt theme
  (`terminal/ohmyposh.json`), generated by `icons/generate_ohmyposh.py` from
  the shared `icons/palette.py` coral/warm-gray values: coral git-branch
  segment and prompt character, warm-gray path segment. Second entry under
  the "CLI / terminal theme support" roadmap section, following the same
  distribution model as the Starship preset — downloadable from the README,
  excluded from the `.vsix` via `.vscodeignore`.

### v0.7.3
- Added a Starship (https://starship.rs) prompt preset
  (`terminal/starship.toml`), generated by `icons/generate_starship.py`
  from the shared `icons/palette.py` coral/warm-gray values: coral prompt
  character/git-branch/git-status, warm-gray directory/duration segments.
  First entry under the "CLI / terminal theme support" roadmap section —
  downloadable from the README, excluded from the `.vsix` via
  `.vscodeignore` since a VS Code extension can't install a shell config.

### v0.7.2
- Added a "Recommended extensions" section to the README: a curated
  `.vscode/extensions.json` snippet (Prettier, Ruff, `golang.go`,
  rust-analyzer, Error Lens) plus a matching `settings.json` snippet
  (`editor.formatOnSave`, per-language `editor.defaultFormatter`
  overrides). Config/docs only, no extension code. Also notes that Error
  Lens's line/gutter/scrollbar marks inherit this theme's existing
  `editorError`/`editorWarning` red/amber split automatically.

### v0.7.1
- Added `icons/palette.py` as the single source of truth for the coral
  accent (`#D97757`) and warm-gray neutral (`#C3C2B7`) hex values, which
  were previously duplicated by hand across all 4 `themes/*.json` color
  themes and hardcoded again in `icons/generate_icons.py`'s `CLAY`
  constant. `generate_icons.py` now imports `CORAL_RGB` from it instead of
  hardcoding the RGB tuple, and `icons/validate_theme.py` gained a check
  that both palette colors actually appear in every color theme's
  `colors` block, to catch drift. Prerequisite for the terminal-emulator
  and shell-prompt generators later in this file.

### v0.7.0
- Added a "Get Started with Clay Terminal" walkthrough
  (`contributes.walkthroughs`): three steps — "Set File Icon Theme" →
  "Set Product Icon Theme" → "Pick a Color Variant" — each with a command
  button and a completion event tied to the matching setting. Purely
  declarative, no `main`/`activationEvents` added. Directly addresses the
  "installed but can't see the icons" confusion, since only the color
  theme applies automatically on install.

### v0.6.5
- Backfilled `CHANGELOG.md` entries for 0.6.1-0.6.4, which had fallen
  behind actual releases.

### v0.6.4
- Terminal ANSI color regression guard: `icons/validate_theme.py` now
  asserts all 16 `terminal.ansi*` keys (8 colors × normal/Bright) are
  present in every theme JSON's `colors` block, so a future edit can't
  silently drop one. All 4 variants already had all 16; this locks that
  in.

### v0.6.3
- Indent guide / ruler consistency check: the dark theme's
  `editorRuler.foreground` (`#26261f`) didn't match
  `editorIndentGuide.background1` (`#2e2d27`), unlike the other 3 variants
  where ruler foreground and indent guide background are the same color.
  Fixed the dark theme to follow the same pattern.

### v0.6.2
- Added an Open VSX Registry badge and publish step, so the extension is
  also available outside the VS Code Marketplace.

### v0.6.1
- Diagnostic color polish: added `editorOverviewRuler.errorForeground`/
  `.warningForeground` (scrollbar marks) and `editorGutter.errorBackground`/
  `.warningBackground` (gutter strip) to all 4 color theme variants, so a
  squiggle, its scrollbar mark, and its gutter mark all point at the same
  line consistently. Also added `editorUnnecessaryCode.opacity` (fades
  unused imports/dead code) to the dark and light variants, and
  `editorUnnecessaryCode.border` to the two high-contrast variants per VS
  Code's accessibility guidance (fading isn't appropriate in HC themes).

### v0.6.0
- Extended the file icon theme with Elixir, Zig, Haskell, R, Solidity,
  Astro, and Prisma.
- Added test explorer colors to all 4 color theme variants.
- Added notification, debug, and problems-panel colors to all 4 color
  theme variants.
- Added a "Recommended settings" section to the README.
- Tuned Marketplace keywords for discoverability.

### v0.5.0
- Added the `Clay Terminal Icons` product icon theme (chevrons, folders,
  git glyphs).
- Extended the file icon theme with 12 more languages: C, C++, C#, Dart,
  GraphQL, Kotlin, Lua, PHP, Ruby, Svelte, Swift, Terraform.
- Added `icons/validate_theme.py` and a GitHub Actions CI workflow.
