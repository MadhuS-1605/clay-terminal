# Changelog

## 0.8.23

- Added `diffEditor.move.border`, `diffEditor.moveActive.border`, and `diffEditor.unchangedRegionShadow` to all 4 color theme variants — the diff editor's move-detection feature (the border VS Code draws around text it detects as moved rather than just inserted/deleted) and the shadow cast around collapsed "N unchanged lines" region widgets (shown when viewing a diff with large unchanged spans) previously had no theme color at all, falling back to VS Code's generic gray/orange/black defaults on a surface used every time a git diff or PR review is opened. Reused each theme's existing `descriptionForeground` hex for the resting move border (a muted neutral, matching VS Code's own default being a plain gray distinct from the insert/delete accents), existing `editorWarning.foreground` (amber) for the active/hovered move border (matching VS Code's own default being an orange highlight, and already an accent distinct from the green/red insert/delete colors), and existing `widget.shadow` for the unchanged-region shadow — the same shadow reuse pattern already used for `editorStickyScroll.shadow` in 0.8.17 — no new hex values introduced. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so VS Code's actual source (`registrations.contribution.ts` in the diff editor widget) was fetched to check for diff-editor color ids beyond the already-themed insert/delete/border/diagonalFill set; a grep for `diffEditor.move` and `unchangedRegionShadow` across all 4 theme JSON files found zero matches, confirming a real, previously untouched gap. Also backfilled the README's feature-summary sentence with the `settings.*` (0.8.22) mention it had been missing since that release shipped. Color-theme JSON only, no code.

## 0.8.22

- Added `settings.headerForeground`, `.modifiedItemIndicator`, `.headerBorder`, `.sashBorder`, `.dropdownBackground`, `.dropdownForeground`, `.dropdownBorder`, `.dropdownListBorder`, `.checkboxBackground`, `.checkboxForeground`, `.checkboxBorder`, `.textInputBackground`, `.textInputForeground`, `.textInputBorder`, `.numberInputBackground`, `.numberInputForeground`, `.numberInputBorder`, and `.focusedRowBorder` to all 4 color theme variants (plus `.focusedRowBackground` and `.rowHoverBackground` in the dark/light variants, matching VS Code's own precedent of leaving those two unset in HC themes) — the Settings editor (opened via the gear icon, `Ctrl+,`, or searching any setting) previously had no theme color at all for its header, dropdowns, checkboxes, text/number inputs, modified-setting indicator, or row highlighting, a surface opened on essentially every VS Code setup pass. Reused each theme's existing `dropdown.background`/`.border` for the dropdown chrome, existing `input.background`/`.foreground`/`.border` for checkbox/text-input/number-input chrome, existing top-level `foreground` for header text, existing `button.background` (coral) for the modified-setting indicator, existing `panel.border` for the header/sash borders, existing `editorWidget.border` for the dropdown list border, existing `focusBorder` for the focused-row border, and existing `list.activeSelectionBackground`/`.hoverBackground` for the focused/hovered row fill — no new hex values introduced. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so VS Code's actual source (`settingsEditorColorRegistry.ts`) was fetched to check the full `settings.*` color-key set and its default fallbacks, same approach as the 0.8.9/0.8.16/0.8.19 cycles; a grep for `settings\.` across all 4 theme JSON files found zero matches, confirming a real, previously untouched gap. `settings.settingsHeaderHoverForeground` was left unset, matching the precedent of skipping optional translucent-derivative sub-properties (e.g. `editorGhostText.border` in 0.8.5). Color-theme JSON only, no code.

## 0.8.21

- Added `inputValidation.errorBackground`, `.errorBorder`, `.warningBackground`, `.warningBorder`, `.infoBackground`, and `.infoBorder` to all 4 color theme variants — the background/border shown under an input box when VS Code flags it (an invalid rename or file name, an invalid regex in the Find/Replace widget, a bad Quick Input value) previously had no theme color at all, falling back to VS Code's generic blue/amber/red on a surface that only appears when something needs the user's attention. Reused each theme's existing `editorError.foreground`/`editorWarning.foreground`/`editorInfo.foreground` hex for the solid border (the same severity-accent reuse already used for `editorMarkerNavigationError/Warning/Info.background`) and the same hex plus a `33` alpha for the translucent background (the same convention already used for `editorInlayHint.background` and `editorBracketPairGuide.background1-6`) — no new hex values introduced. The two high-contrast variants also set the matching `inputValidation.*Foreground` explicitly to the theme's own top-level `foreground`, mirroring VS Code's own HC default (`foreground`) rather than leaving it unset as in dark/light, where VS Code's own default is already unset. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so VS Code's actual source (`inputColors.ts`) was fetched to check the full `inputValidation.*` color-key set and its defaults; a grep for `inputValidation` across all 4 theme JSON files found zero matches, confirming a real, previously untouched gap. Color-theme JSON only, no code.

## 0.8.20

- Added `editorActionList.background`, `.foreground`, `.focusBackground`, and `.focusForeground` to all 4 color theme variants — the Quick Fix/Code Action dropdown list (shown by clicking the already-themed lightbulb icon, or pressing `Ctrl+.`/`Cmd+.`) previously had no theme color for its own list chrome, falling back to VS Code's generic defaults on a surface used every time a code action or refactoring is picked. Reused each theme's existing `editorWidget.background`/`.foreground` (0.8.15) for the list's own chrome and existing `list.activeSelectionBackground`/`.foreground` for the focused action row — no new hex values introduced. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so VS Code's actual source (`listColors.ts`) was fetched to check the full color-key set again, same as the 0.8.16/0.8.19 cycles; `editorActionList.*` is a real, documented VS Code color id distinct from the already-themed `editorLightBulb`/`editorLightBulbAutoFix` (icon only, 0.7.13) and `editorWidget` (generic chrome, 0.8.15), and a grep for `editorActionList` across all 4 theme JSON files found zero matches, confirming a real, previously untouched gap. Color-theme JSON only, no code.

## 0.8.19

- Added `list.highlightForeground` and `list.focusHighlightForeground` to all 4 color theme variants — the fuzzy-match highlight color for list/tree based views (the Explorer's filter-as-you-type, Search results, Open Editors, Quick Open's result list, and the breadcrumb picker dropdown) previously had no theme color at all, falling back to VS Code's generic blue (`#2AAAFF` dark / `#0066BF` light) on a surface used every time a file is fuzzy-filtered in the Explorer or opened via Quick Open. Reused each theme's existing `button.background` coral hex for both keys — the same full-opacity reuse pattern already used for `editorSuggestWidget.highlightForeground`/`.focusHighlightForeground` (0.8.2) and `editorHoverWidget.highlightForeground` (0.8.9), which theme the equivalent matched-text highlight for the autocomplete widget and hover tooltip — no new hex values introduced. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so VS Code's actual source (`listColors.ts`) was fetched to check the full `list.*` color-key set and its default fallbacks; a grep for both keys across all 4 theme JSON files found zero matches, confirming a real, previously untouched gap. Color-theme JSON only, no code.

## 0.8.18

- Added `keybindingLabel.background`, `.foreground`, `.border`, and `.bottomBorder` to all 4 color theme variants — the key-cap chip styling used by the Keyboard Shortcuts editor's Keybinding column, the Command Palette's shortcut hints next to each command, and hover tooltips that render `<kbd>`-style keybindings previously had no theme color at all, falling back to VS Code's generic defaults on a surface shown next to essentially every command in the Command Palette. Reused each theme's existing `editorLineNumber.foreground` hex plus a `33` alpha (the same translucent-chip convention already used for `editorInlayHint.background` and `editorBracketPairGuide.background1-6`) for the chip's own background, existing top-level `foreground` for its text, existing `dropdown.border` (identical to `editorWidget.border` in every variant) for the chip's border, and existing `panel.border` for the bottom edge that gives the chip its slight 3D key-cap depth — no new hex values introduced. In both high-contrast variants `panel.border` and `dropdown.border` already share the same hex, so the border and bottom-border collapse to one flat color there, consistent with how those two variants already reuse a single border color across most other widgets. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so the theme JSON was checked against VS Code's full color-theme key set again, same as the 0.7.12-0.8.17 cycles; a grep for `keybindingLabel` across all 4 theme JSON files found zero matches, confirming a real, previously untouched gap on a surface visible every time the Command Palette is opened. Color-theme JSON only, no code.

## 0.8.17

- Added `editorStickyScroll.background`, `.border`, `.shadow`, and `editorStickyScrollHover.background` to all 4 color theme variants — sticky scroll (the pinned function/class/block scope lines shown at the top of the editor, `editor.stickyScroll.enabled`, on by default since VS Code 1.81) previously had no theme color at all, falling back to VS Code's generic defaults on a surface visible on essentially every working day in any file with nested scopes. Reused each theme's existing `editor.background` for the pinned lines' own background — the same reuse pattern already used for `breadcrumb.background` (0.8.7), since both are bars pinned to the top of the editor rather than floating widgets — existing `editorGroupHeader.tabsBorder` hex for the separating border beneath the pinned lines (the same hex already reused for the quick-input section separator in 0.8.6), existing `widget.shadow` for the shadow cast on content scrolling underneath, and existing `list.hoverBackground` for the hovered-line fill — no new hex values introduced. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so the theme JSON was checked against VS Code's full color-theme key set again, same as the 0.7.12-0.8.16 cycles; a grep for `stickyscroll` (case-insensitive) across all 4 theme JSON files found zero matches, confirming a real, previously untouched gap. Color-theme JSON only, no code.

## 0.8.16

- Added `commandCenter.foreground`, `.activeForeground`, `.background`, `.activeBackground`, `.border`, `.activeBorder`, and `.inactiveBorder` to all 4 color theme variants — the title-bar Command Center (the search/breadcrumb box shown in the title bar, enabled by default since VS Code 1.76) previously had no theme color at all, falling back to VS Code's generic defaults on a surface visible on essentially every working day. Reused each theme's existing `dropdown.background`/`.border` for the widget's own chrome (the same full-opacity reuse pattern already used for `quickInput`/`menu`/`editorSuggestWidget`/`breadcrumbPicker`), existing `titleBar.activeForeground` for its default text/icon color (already identical to top-level `foreground` in every variant, since the title bar already renders at full brightness), existing `list.hoverBackground` for the hover/active-state fill, existing `focusBorder` for the hover/active-state border, and existing `titleBar.border` for the inactive-window border — no new hex values introduced. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so VS Code's actual CSS was checked instead — fetching `titlebarpart.css` from VS Code's source confirmed the exact `--vscode-commandCenter-*` custom-property names it consumes (`foreground`, `background`, `border`, `inactiveBorder`, `activeForeground`, `activeBackground`, `activeBorder`), and a grep for `commandCenter` across all 4 theme JSON files found zero matches, confirming a real, previously untouched gap. Also backfilled the README's feature-summary sentence with the `editorWidget` (0.8.15) and `editorMarkerNavigation` (0.8.14) mentions it had been missing since those releases. Color-theme JSON only, no code.

## 0.8.15

- Added `editorWidget.background`, `.foreground`, and `.border` to all 4 color theme variants — the generic editor-widget chrome used by Find/Replace, Rename Symbol, Parameter Hints, and other inline editor overlays previously had no theme color at all, falling back to VS Code's generic defaults on a surface opened essentially every time a file is searched (`Ctrl+F`) or a symbol is renamed (`F2`). Reused each theme's existing `editorHoverWidget.background`/`.border` hex (itself `dropdown.background`/`.border`) for the widget's own chrome, and existing top-level `foreground` for its text — the same full-opacity reuse pattern already used for the `editorHoverWidget`/`quickInput`/`menu` work in 0.8.9/0.8.6/0.8.8 — no new hex values introduced. `editorWidget.resizeBorder` was left unset, matching the precedent of leaving optional, rarely-rendered sub-properties unset. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so the theme JSON was checked against VS Code's full color-theme key set again, same as the 0.7.12-0.8.14 cycles; a grep for `editorWidget` across all 4 theme JSON files found zero matches, confirming a real, previously untouched gap distinct from the already-themed `editorHoverWidget` (hover tooltips only) and `editorSuggestWidget` (autocomplete only). Color-theme JSON only, no code.

## 0.8.14

- Added `editorMarkerNavigation.background`, `editorMarkerNavigationError.background`, `editorMarkerNavigationWarning.background`, and `editorMarkerNavigationInfo.background` to all 4 color theme variants — the marker navigation widget (the inline popover shown when pressing F8/Shift+F8 or clicking a squiggle's "Go to Next/Previous Problem" arrows) previously had no theme color at all, falling back to VS Code's generic defaults on a surface used every time a diagnostic is navigated inline. Reused each theme's existing `editor.background` for the widget's own chrome and existing `editorError.foreground`/`editorWarning.foreground`/`editorInfo.foreground` for the three severity accents — the same full-opacity reuse pattern already used for `editorGutter.errorBackground`/`.warningBackground` since v0.6.1 — no new hex values introduced. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so the theme JSON was checked against VS Code's full color-theme key set again, same as the 0.7.12-0.8.13 cycles; a grep for `markerNavigation` across all 4 theme JSON files found zero matches, confirming a real, previously untouched gap directly adjacent to the existing error/warning/info diagnostic work. Color-theme JSON only, no code.

## 0.8.13

- Added `editorCodeLens.foreground` to all 4 color theme variants — CodeLens annotations (the "N references", test-run, and Git Blame-style text shown above functions/classes by the built-in reference provider, the already-themed test explorer, and common extensions) previously had no theme color at all, falling back to VS Code's generic default on a surface visible on essentially every working day. Reused each theme's existing `descriptionForeground` hex — the same muted-text value already reused for `editorGhostText.foreground` and `editorInlayHint.foreground` — no new hex values introduced. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so the theme JSON was checked against VS Code's full color-theme key set again, same as the 0.7.12-0.8.12 cycles; a grep for `codelens` (case-insensitive) across all 4 theme JSON files found zero matches, confirming a real, previously untouched gap. Color-theme JSON only, no code.

## 0.8.12

- Added `editorBracketPairGuide.background1`-`.background6` and `.activeBackground1`-`.activeBackground6` to all 4 color theme variants — the vertical bracket-pair guide lines (`editor.guides.bracketPairs`, already enabled by this extension's own recommended settings alongside `bracketPairColorization.enabled`) previously had no theme color at all, so the connector lines rendered invisible/transparent even though the bracket characters themselves are colorized via `editorBracketHighlight.foreground1-6`. Reused each theme's existing `editorBracketHighlight.foreground1-6` hex values for both: a `33` alpha (~20%, matching the existing `editorInlayHint.background` convention) for the resting `background1-6` so the guides stay subtle, and the solid, full-opacity hex for `activeBackground1-6` so the guide enclosing the cursor's current bracket pair reads clearly — no new hex values introduced. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so the theme JSON was checked against VS Code's full color-theme key set again, same as the 0.7.12-0.8.11 cycles; a grep for `editorBracketPairGuide` across all 4 theme JSON files found zero matches, confirming a real, previously untouched gap directly adjacent to the existing `editorBracketHighlight` work. Color-theme JSON only, no code.

## 0.8.11

- Added `tree.indentGuidesStroke` to all 4 color theme variants — the Explorer file tree (and other tree-based views, e.g. Outline/Timeline) previously had no theme color for its indent guides, falling back to VS Code's generic default even though the editor's own indent guides (`editorIndentGuide.background1`/`.activeBackground1`) have been themed since early releases. Reused each theme's existing `editorIndentGuide.background1` hex so the Explorer's nesting lines read consistently with the editor's — no new hex values introduced. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so the theme JSON was checked against VS Code's full color-theme key set again, same as the 0.7.12-0.8.10 cycles; a grep for `indentGuidesStroke` across all 4 theme JSON files found zero matches, confirming a real, previously untouched gap on a surface (the file Explorer) visible on essentially every working day. Color-theme JSON only, no code.

## 0.8.10

- Added `statusBarItem.errorBackground`, `.errorForeground`, `.warningBackground`, `.warningForeground`, `.remoteBackground`, and `.remoteForeground` to all 4 color theme variants — the status-bar badges shown for the editor's error/warning counts and the remote-connection indicator (Remote-SSH/WSL/Containers/Codespaces) previously had no theme color at all, falling back to VS Code's generic defaults on a surface visible on essentially every working day. Reused each theme's existing `editorError.foreground`/`editorWarning.foreground` for the error/warning badge fills (the same reds/ambers already used for the squiggle, gutter, and overview-ruler marks) and existing `badge.background`/`.foreground` (the coral accent pairing already used for the editor's other count badges) for the remote-indicator fill. For the badge text color, computed WCAG contrast ratios across all 4 themes showed the theme's existing `statusBar.debuggingForeground` (already paired with the similarly accent-colored `statusBar.debuggingBackground` fill) reads far better against both the error and warning fills than the generic top-level `foreground` in nearly every case — most notably in the high-contrast variants, where the raw `foreground` pairing dropped as low as a 1.83:1 ratio — so both badge foregrounds reuse `statusBar.debuggingForeground` instead. No new hex values introduced. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so the theme JSON was checked against VS Code's full color-theme key set again, same as the 0.7.12-0.8.9 cycles; a grep for `statusBarItem` across all 4 theme JSON files found zero matches, confirming a real, previously untouched gap. Color-theme JSON only, no code.

## 0.8.9

- Added `editorHoverWidget.background`, `.border`, `.foreground`, `.statusBarBackground`, and `.highlightForeground` to all 4 color theme variants — the hover tooltip (shown on hovering a symbol for type info, docs, or a diagnostic message) previously had no theme color at all, falling back to VS Code's generic defaults on one of the most frequently seen UI surfaces during everyday coding. Reused each theme's existing `dropdown.background`/`.border` for the tooltip's own chrome (consistent with how `editorSuggestWidget.background`/`.border` reuse the same dropdown surface), existing top-level `foreground` for its text, existing `statusBar.background` for the small status-bar strip at the bottom of multi-part hovers, and existing `button.background` (the coral accent) for highlighted text — no new hex values introduced. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so the theme JSON was checked against VS Code's full color-theme key set again, same as the 0.7.12-0.8.8 cycles; a grep for `hoverWidget`/`editorHoverWidget` across all 4 theme JSON files found zero matches, confirming a real, previously untouched gap. Color-theme JSON only, no code.

## 0.8.8

- Added `menu.background`, `.foreground`, `.border`, `.separatorBackground`, `.selectionBackground`, and `.selectionForeground` to all 4 color theme variants — the right-click context menu and the File/Edit/View menu bar previously had no theme color at all, falling back to VS Code's generic defaults on one of the most frequently used UI surfaces in the editor. Reused each theme's existing `dropdown.background`/`.border` for the menu's own chrome (consistent with how `quickInput.background`/`editorSuggestWidget.background` reuse the same dropdown surface), existing top-level `foreground` for its text, existing `dropdown.border` again for the separator line between menu groups, and existing `list.activeSelectionBackground`/`.activeSelectionForeground` for the hovered/selected item (consistent with other selection lists in the theme). `menu.selectionBorder` was left unset — VS Code's own built-in themes mostly skip it too, and it isn't needed for the selected item to read clearly against `menu.selectionBackground`. No new hex values introduced. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so the theme JSON was checked against VS Code's full color-theme key set again, same as the 0.7.12-0.8.7 cycles; `grep -c "\"menu\\."` across all 4 theme JSON files found zero matches, confirming a real, previously untouched gap on a highly visible, frequently used surface. Color-theme JSON only, no code.

## 0.8.7

- Added `breadcrumb.background`, `.foreground`, `.focusForeground`, `.activeSelectionForeground`, and `breadcrumbPicker.background` to all 4 color theme variants — the breadcrumb bar at the top of the editor (file-path navigation, enabled by default) previously had no theme color for its own chrome, only for the symbol-kind icons inside it (added in 0.8.0), falling back to VS Code's generic defaults for the bar's background/text. Reused each theme's existing `editor.background` for the bar background, existing `descriptionForeground` for the muted path-segment text, existing top-level `foreground` for the focused/active-selection segment (full brightness on interaction, same escalation pattern as `tab.inactiveForeground`/`.activeForeground`), and existing `dropdown.background` for the breadcrumb picker dropdown (consistent with how `quickInput.background`/`editorSuggestWidget.background` reuse the same dropdown surface). No new hex values introduced. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so the theme JSON was checked against VS Code's full color-theme key set again, same as the 0.7.12-0.8.6 cycles; `grep -ic breadcrumb` across all 4 theme JSON files found zero matches, confirming a real gap directly adjacent to the 0.8.0 symbolIcon work — the breadcrumb bar's icons were themed, its own bar wasn't. Color-theme JSON only, no code.

## 0.8.6

- Added `quickInput.background`, `.foreground`, `quickInputTitle.background`, `quickInputList.focusBackground`, `.focusForeground`, `.focusIconForeground`, `pickerGroup.foreground`, and `pickerGroup.border` to all 4 color theme variants — the Quick Open / Command Palette widget (`Ctrl+P`/`Cmd+P`, `Ctrl+Shift+P`) previously had no theme color at all, falling back to VS Code's generic defaults for one of the most frequently used UI surfaces in the editor. Reused each theme's existing `dropdown.background`/`foreground` for the picker's own chrome (consistent with how `editorSuggestWidget.background`/`.foreground` were reused for the similar autocomplete popup in 0.8.2), existing `editorGroupHeader.tabsBackground` for the title bar, existing `list.focusBackground`/`.activeSelectionForeground` for the focused row, and existing `descriptionForeground`/`editorGroupHeader.tabsBorder` for the "recently opened" section-header text/separator — no new hex values introduced. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so the theme JSON was checked against VS Code's full color-theme key set again, same as the 0.7.12-0.8.5 cycles; a grep for `quickInput`/`pickerGroup` across all 4 theme JSON files found zero matches, confirming a real, previously untouched gap on a highly visible, frequently used surface. Color-theme JSON only, no code.

## 0.8.5

- Added `editorGhostText.foreground` to all 4 color theme variants — the inline-suggestion "ghost text" shown by Copilot/IntelliCode and VS Code's own built-in word-based suggestions had no theme color, falling back to a generic muted default instead of the theme's own palette. Reused each theme's existing `descriptionForeground`/`editorInlayHint.foreground` hex (the same muted hint color already used for inlay hints) so ghost text reads consistently with other inline hint UI — no new hex values introduced. `editorGhostText.border` was left unset (VS Code's own built-in themes don't set it either, and it isn't needed for the ghost text to read clearly against the editor background) and `editorGhostText.background` was skipped as it's a deprecated color ID per VS Code's own theme-color reference. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so the theme JSON was checked against VS Code's full color-theme key set again, same as the 0.7.12-0.8.4 cycles; `grep -ic ghostText` across all 4 theme JSON files found zero matches, confirming a real, previously untouched gap. Color-theme JSON only, no code.

## 0.8.4

- Added `gitDecoration.conflictingResourceForeground`, `.stageModifiedResourceForeground`, `.stageDeletedResourceForeground`, and `.submoduleResourceForeground` to all 4 color theme variants — the Source Control view and file-explorer badges previously had no theme color for merge conflicts, staged changes, or submodules, falling back to VS Code's generic defaults for 4 of the 9 real `gitDecoration.*` color IDs (only `added`/`modified`/`deleted`/`untracked`/`ignored` were set). Reused each theme's existing `editorError.foreground` (same hex as `gitDecoration.deletedResourceForeground`) for conflicting resources, existing `gitDecoration.modifiedResourceForeground`/`.deletedResourceForeground` hexes for their staged counterparts, and existing `descriptionForeground` for submodules — no new hex values introduced. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so the theme JSON was checked against VS Code's full color-theme key set again, same as the 0.7.12-0.8.3 cycles; `grep` for `conflictingResourceForeground`/`stageModifiedResourceForeground`/`stageDeletedResourceForeground`/`submoduleResourceForeground` across all 4 theme JSON files found zero matches, confirming a real gap directly adjacent to the other 5 already-set `gitDecoration.*` keys. Color-theme JSON only, no code.

## 0.8.3

- Added `terminal.border` and `terminal.selectionBackground` to all 4 color theme variants — the integrated terminal panel previously had no border or text-selection color set, falling back to VS Code's generic defaults (which don't match the theme's coral/warm-gray palette) despite the terminal being this extension's namesake surface. Reused each theme's existing `panel.border` for the terminal border (consistent with other panels) and existing `editor.selectionBackground` for the terminal selection (consistent with editor text selection) — no new hex values introduced. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so the theme JSON was checked against VS Code's full color-theme key set again, same as the 0.7.12-0.8.2 cycles; `grep -o "\"terminal[^\"]*\""` across the theme JSON showed only `terminal.background`/`.foreground`/the 16 ANSI colors/`terminalCursor.foreground` set, confirming `terminal.border` and `terminal.selectionBackground` (both real, documented VS Code terminal color IDs) were untouched gaps. Color-theme JSON only, no code.

## 0.8.2

- Added `editorSuggestWidget.background`, `.border`, `.foreground`, `.selectedBackground`, `.selectedForeground`, `.selectedIconForeground`, `.highlightForeground`, and `.focusHighlightForeground` (the autocomplete/IntelliSense popup's own chrome, as opposed to the symbol-kind icon colors inside it added in 0.8.0) to all 4 color theme variants. Reused each theme's existing `dropdown.background`/`.border` for the popup's own background/border, existing `foreground` for its text, existing `list.activeSelectionBackground`/`.activeSelectionForeground` for the selected row (consistent with how other selection lists in the theme are colored), and existing `button.background` (the coral accent) for the matched-character highlight, matching the same coral used for find-match highlighting elsewhere — no new hex values introduced. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so the theme JSON was checked against VS Code's full color-theme key set again, same as the 0.7.12-0.8.1 cycles; `grep -ri editorSuggestWidget` across all 4 theme JSON files found zero matches, confirming a real gap directly adjacent to the symbolIcon work shipped in 0.8.0 — the suggest widget's icons were themed but its own background/border/selection chrome wasn't. Color-theme JSON only, no code.

## 0.8.1

- Added `textLink.foreground`, `textLink.activeForeground`, `textPreformat.foreground`, `textBlockQuote.background`, `textBlockQuote.border`, `textCodeBlock.background`, and `textSeparator.foreground` to all 4 color theme variants — these color Markdown preview rendering (README/docs preview) and the extension's own "Get Started" walkthrough content (shipped in 0.7.0), both of which render raw Markdown through VS Code's generic text colors unless a theme sets these. Reused each theme's existing `button.background`/`button.hoverBackground` for the link/active-link pair, existing `symbolIcon.stringForeground` for inline code (consistent with how literal text is colored elsewhere), existing `editorIndentGuide.background1` for blockquote/code-fence backgrounds (a subtle, already-established structural tint, distinguishable from the editor/panel background in all 4 variants including both high-contrast ones), existing `button.background` for the blockquote's accent border, and existing `editorRuler.foreground` for the horizontal-rule separator — no new hex values introduced. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so the theme JSON was checked against VS Code's full color-theme key set again, same as the 0.7.12-0.8.0 cycles; `grep` for `textLink`/`textPreformat`/`textBlockQuote`/`textCodeBlock`/`textSeparator` across all 4 theme JSON files found zero matches, confirming a real, previously untouched gap that's directly visible given the walkthrough already ships Markdown content. Color-theme JSON only, no code.

## 0.8.0

- Added `symbolIcon.*` colors (`classForeground`, `interfaceForeground`, `structForeground`, `enumeratorForeground`, `enumeratorMemberForeground`, `functionForeground`, `methodForeground`, `constructorForeground`, `namespaceForeground`, `moduleForeground`, `packageForeground`, `typeParameterForeground`, `variableForeground`, `constantForeground`, `propertyForeground`, `fieldForeground`, `keywordForeground`, `operatorForeground`, `stringForeground`, `numberForeground`) to all 4 color theme variants — these color the symbol-kind icons shown in the Outline view, breadcrumbs, and the suggest/autocomplete widget. Each key reuses that theme's existing semantic-token color for the matching construct (e.g. `symbolIcon.classForeground` = the theme's `class` semantic color), grouping related kinds onto the same existing hex (struct/enumerator/namespace/module/package share their nearest semantic cousin) — no new hex values introduced. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so the theme JSON was checked against VS Code's full color-theme key set again; `grep -ic symbolIcon` across all 4 theme JSON files found zero matches, confirming a real, previously untouched gap. The full `symbolIcon.*` set also includes kinds without a clean existing semantic match in this theme (array, boolean, color, event, file, folder, key, null, object, reference, snippet, text, unit) — left unset rather than inventing new design decisions for them. Color-theme JSON only, no code.

## 0.7.14

- Added `editorInlayHint.foreground`, `editorInlayHint.background`, `editorInlayHint.typeForeground`, and `editorInlayHint.parameterForeground` (the inline type/parameter-name hints shown by TS/Python/Rust-analyzer) to all 4 color theme variants. Reused each theme's existing muted foreground for the general hint text, existing type/class semantic color for `typeForeground`, and existing parameter semantic color for `parameterForeground`, with a translucent badge background built from the theme's own `editorLineNumber.foreground` hex plus alpha — no new hex values introduced. Grounded find for this cycle: `editorInlayHint.*` was flagged as a real gap in ROADMAP.md's "Language tooling integration" section after the 0.7.13 cycle, confirmed via `grep -i inlayHint` across all 4 theme JSON files finding none. Color-theme JSON only, no code.

## 0.7.13

- Added `editorLightBulb.foreground` and `editorLightBulbAutoFix.foreground` (the quick-fix lightbulb icon colors shown by linters/formatters/language servers offering code actions) to all 4 color theme variants, reusing each theme's existing `editorWarning.foreground`/`editorInfo.foreground` values respectively — matching VS Code's own default semantic split (plain suggestion vs. auto-fixable) without introducing new hex values. Grounded find for this cycle: the active roadmap sections were all either tagged (needs go-ahead) or needed a human (the icon-theme screenshot), so the theme JSON was checked against VS Code's full color-theme key set again, same as the 0.7.12 cycle; the lightbulb colors stood out as a real gap directly under the still-open "Language tooling integration" roadmap section, which had no concrete items yet. Color-theme JSON only, no code.

## 0.7.12

- Added `editorOverviewRuler.infoForeground` (scrollbar mark for info-level diagnostics) to all 4 color theme variants, set to the same color as each theme's existing `editorInfo.foreground` — following the same pattern already used for `editorOverviewRuler.errorForeground`/`.warningForeground` (mirroring `editorError.foreground`/`editorWarning.foreground`) added in 0.6.1. That earlier pass covered error and warning scrollbar marks but missed info; VS Code doesn't have an info-level gutter color (only error/warning gutter marks exist in its theme API), so gutter marks are unaffected. Color-theme JSON only, no code.

## 0.7.11

- Added `editor.fontLigatures: true` to the README's "Recommended settings" snippet, with a note that JetBrains Mono/Berkeley Mono (already recommended there) ship ligature glyphs for `=>`, `!=`, `>=` and similar. Doc/config only. Ships the "Extension pack recommendation" item under ROADMAP.md's "Features beyond color/icons" section — the ligature-font-friendly setup half of it; the `.vscode/extensions.json` half was already covered by the "Recommended extensions" section added in 0.7.2.

## 0.7.10

- Added a Powerlevel10k color override (`terminal/p10k-clay-terminal.zsh`), generated by a new `icons/generate_p10k.py` from the shared `icons/palette.py` coral/warm-gray values. Unlike the other prompt/terminal generators, this doesn't produce a full replacement config — Powerlevel10k's own `~/.p10k.zsh` is a large file from its `p10k configure` wizard — so it's a small snippet meant to be sourced *after* it, overriding just the directory/git/prompt-character colors. Downloadable, not bundled in the `.vsix`. Last item shipped under ROADMAP.md's "CLI / terminal theme support" section; that roadmap item is now fully shipped.

## 0.7.9

- Added a Kitty color scheme (`terminal/kitty.conf`), generated by a new `icons/generate_kitty.py` directly from the dark theme's own `terminal.ansi*` colors — no duplicated hex values. Downloadable, not bundled in the `.vsix` — fourth and final format shipped under ROADMAP.md's "Terminal emulator color schemes" item, after Windows Terminal in 0.7.6, iTerm2 in 0.7.7, and Alacritty in 0.7.8. That roadmap item is now fully shipped.

## 0.7.8

- Added an Alacritty color scheme (`terminal/alacritty.toml`), generated by a new `icons/generate_alacritty.py` directly from the dark theme's own `terminal.ansi*` colors — no duplicated hex values. Downloadable, not bundled in the `.vsix` — third format shipped under ROADMAP.md's "Terminal emulator color schemes" item, after Windows Terminal in 0.7.6 and iTerm2 in 0.7.7; Kitty remains.

## 0.7.7

- Added an iTerm2 color preset (`terminal/clay-terminal.itermcolors`), generated by a new `icons/generate_itermcolors.py` directly from the dark theme's own `terminal.ansi*` colors — no duplicated hex values, written as a valid property list via Python's `plistlib`. Downloadable, not bundled in the `.vsix` — second format shipped under ROADMAP.md's "Terminal emulator color schemes" item, after Windows Terminal in 0.7.6; Alacritty/Kitty remain.

## 0.7.6

- Added a Windows Terminal color scheme (`terminal/windows-terminal.json`), generated by a new `icons/generate_windows_terminal.py` directly from the dark theme's own `terminal.ansi*` colors — no duplicated hex values, unlike the Starship/Oh My Posh generators which import from `icons/palette.py`. Downloadable, not bundled in the `.vsix` — first format shipped under ROADMAP.md's "Terminal emulator color schemes" item; iTerm2 and Alacritty/Kitty remain.

## 0.7.5

- Added an Oh My Posh (https://ohmyposh.dev) prompt theme (`terminal/ohmyposh.json`), generated from the shared coral/warm-gray palette via a new `icons/generate_ohmyposh.py` generator, following the same pattern as the Starship preset. Downloadable, not bundled in the `.vsix` — second item shipped under ROADMAP.md's "CLI / terminal theme support" section.

## 0.7.4

- No functional changes. Verifies the CHANGELOG-update step added to the publish workflow in `CLAUDE.md`, after 0.7.2 and 0.7.3 shipped without a changelog entry.

## 0.7.3

- Added a Starship prompt preset (`terminal/starship.toml`), generated from the shared coral/warm-gray palette via a new `icons/generate_starship.py` generator. Downloadable, not bundled in the `.vsix` — first item shipped under ROADMAP.md's "CLI / terminal theme support" section.

## 0.7.2

- Added a "Recommended extensions" section to the README (Prettier, Ruff, `golang.go`, `rust-analyzer`, Error Lens), with a matching per-language default-formatter `settings.json` snippet.

## 0.7.1

- Added `icons/palette.py` as the single source of truth for the coral accent (`#D97757`) and warm-gray neutral (`#C3C2B7`) hex values shared across all 4 `themes/*.json` color themes and `icons/generate_icons.py`. `icons/validate_theme.py` now checks both colors stay present in every color theme, to catch drift.

## 0.7.0

- Added a "Get Started with Clay Terminal" walkthrough (`contributes.walkthroughs`), walking through setting the file icon theme, product icon theme, and color variant — addresses the "installed but can't see the icons" confusion, since only the color theme applies automatically on install.

## 0.6.5

- Backfilled changelog entries for 0.6.1-0.6.4.

## 0.6.4

- Added a terminal ANSI color regression guard to `validate_theme.py`.

## 0.6.3

- Fixed dark theme `editorRuler.foreground` to match the indent guide background.

## 0.6.2

- Added Open VSX publishing to the release workflow, so releases now go to both the VS Code Marketplace and Open VSX.
- Added an Open VSX badge to the README.

## 0.6.1

- Added diagnostic scrollbar/gutter marks and unnecessary-code fading to all 4 color theme variants.

## 0.6.0

- Extended `Clay Terminal Icons` file icon theme with Elixir, Zig, Haskell, R, Solidity, Astro, and Prisma.
- Added test explorer colors (`testing.icon*`, `testing.runAction`) to all 4 color theme variants.
- Added notification, debug, and problems-panel colors (`notificationCenter.*`, `debugIcon.*`, `problemsErrorIcon.*`/`problemsWarningIcon.*`) to all 4 color theme variants, so those UI surfaces use the theme's palette instead of VS Code defaults.
- Added a "Recommended settings" section to the README.
- Tuned Marketplace keywords for discoverability.

## 0.5.0

- Added `Clay Terminal Icons` product icon theme — themed chevrons, folder glyphs, and git icons for the editor UI.
- Extended `Clay Terminal Icons` file icon theme with 12 more languages: C, C++, C#, Dart, GraphQL, Kotlin, Lua, PHP, Ruby, Svelte, Swift, Terraform.
- Added `icons/validate_theme.py` and a GitHub Actions workflow to catch broken icon references in CI.

## 0.4.2

- Fixed Marketplace README badges showing "retired badge" — shields.io retired its `visual-studio-marketplace` badge family; switched to `vsmarketplacebadges.dev`.

## 0.4.1

- Expanded `Clay Terminal Icons` to 79 icons: real brand logos (JS/TS/Python/Go/Rust/Docker/Git/ESLint/Prettier/Webpack/Vite/Jest/Babel/...) plus more folder types (api, database, kubernetes, i18n, vendor, coverage, ...).
- Refined icon proportions — bigger centered logos, tighter card margins, closer to a Material Icon Theme look.
- Fixed icon theme not rendering when the extension is dev-installed via symlink (VS Code fails to resolve icon image paths through symlinks); README now recommends installing the packaged `.vsix` instead.

## 0.4.0

- Added `Clay Terminal Icons`, a matching file icon theme (folders + ~30 file types), bundled in this same extension.

## 0.3.0

- Added `Clay Terminal High Contrast` (hc-black) and `Clay Terminal Light High Contrast` (hc-light) theme variants.
- Added README badges (version, installs, rating).

## 0.2.2

- Added dark/light screenshots to the Marketplace README.
- Trimmed `.github/` and `CLAUDE.md` from the packaged `.vsix`.

## 0.2.1

- Added `repository` field to `package.json`.

## 0.2.0

- Added semantic highlighting, expanded token scopes (JSX/tags, decorators, regex, template literals, markdown).
- Added diff/merge editor colors and bracket-pair colorization.
- Added minimap and peek-view colors.
- Added `Clay Terminal Light` variant.
- Added extension icon, `LICENSE`, and packaging metadata.

## 0.1.0

- Initial release: `Clay Terminal` dark theme.
