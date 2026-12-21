# Changelog

## 0.14.0 — 2026-12-21

- **⚠️ Python docstrings take the comment colour.** `scope_recommendations.comment` gains `string.quoted.docstring` and `string.quoted.docstring punctuation.definition.string`, so a docstring and its quotes read as documentation, like a JSDoc block. Before, both fell into `string`; this reverses what 0.13.0 said about docstring quotes. A port that follows these lists colours docstrings differently, and can drop any override it wrote by hand for them.

## 0.13.0 — 2026-12-20

- **⚠️ Delimiters take the colour of what they delimit.** `scope_recommendations.punct` is bare `punctuation`, which also matched string quotes, comment markers and regex delimiters, so a port that followed the lists as written dimmed quotes to `fg_muted` and lifted `//` and `#` out of the comment colour and its italic. `punctuation.definition.string` now joins `string`, `punctuation.definition.comment` joins `comment`, and `string.regexp punctuation.definition.string` joins `regex`. A port that follows these lists colours those delimiters differently, and can drop any overrides it wrote by hand for them. Python docstring quotes now take `string`, like the docstring itself.
- **⚠️ Python `self` and `cls` take `lang_var` in signatures too.** `lang_var` gains `variable.language.special.cls`, `variable.parameter.function.language.special.self` and `variable.parameter.function.language.special.cls`, so `def f(self)` no longer shows `self` in the parameter colour while `self.x` shows the keyword colour.
- New semantic token types `selfParameter` and `clsParameter` (Pylance) with `lang_var`'s role: `keyword`, italic.
- Gate 3 now checks the fifteen ANSI colours at 4.5:1 on `overlay.find_match` and `overlay.find_match_other`, where a terminal draws search hits, both as `hex` and composited over `bg_terminal`. No value changes: the weakest pair is `ansi.blue` at 4.87:1 and 5.24:1.

## 0.12.0 — 2026-10-15

- **⚠️ The selections lighten the canvas instead of darkening it:** `overlay.selection` is Sunset at 25 % instead of Darkblack at full strength (`hex` `#1d1d1b` to `#4e4d39`, `hexa` `#1d1d1bff` to `#fbba0040`), and `overlay.selection_inactive` is Sunset at 20 % instead of Darkblack at 55 % (`#192231` to `#42453d`, `hexa` `#1d1d1b8c` to `#fbba0033`). Darkblack at full strength stood 9.1 from the canvas, but almost all of that was hue; it was only 5.2 darker. The selection now sits 13.4 lighter than the canvas, the inactive one 10.3. Every port that paints the selection changes with it: VS Code, Windows Terminal, PowerShell and fish.
- **⚠️ Text on a selection needs 3:1 instead of 4.5:1.** A selection is a signal to find, not a surface to read on. Gate 2 checks code text on both selections at 3:1, and gate 3 checks the fifteen ANSI colours on them at 3:1. `fg` keeps 7.13:1; the number orange and the danger red drop to 3.7:1, ANSI blue to 3.31:1. A port that relied on AA contrast for selected text no longer gets it.
- `overlay.word_highlight` and `overlay.word_highlight_strong` drop from 10 % to 8 % (`#2b3744` to `#263446`), so the word highlight stays apart from the unfocused selection.
- Gate 9 now requires `selection` and `selection_inactive` each to be at least 10 lighter than `bg` in OKLab lightness, and `selection_inactive` to be at least 7 from `word_highlight`.

## 0.11.0 — 2026-10-13

- New role `syntax_tokens.extended.primitive_type` (`type`) for `int`, `bool`, `string` and their kin where a grammar spells them as keywords. Scopes: `keyword.type` (C#), `storage.type.primitive` (Java, Groovy, Dart, Objective-C++), `storage.type.built-in` (C, C++, Objective-C, including `size_t`) and Go's `storage.type.*.go`. Before, C# left them in `fg` and C and C++ painted them Sunset like `if` and `return`.
- The `keyword` scopes end in a bare `keyword` catch-all, so keyword scopes no rule names, such as Go's `func`, `var` and `struct`, no longer fall through to `fg`. Go's `type` keyword keeps the keyword colour, and F#'s `keyword.symbol` operators join `operator`.
- More scopes for existing slots: Java class references and base classes (`type`), C++ `std::` scope resolution (`namespace`), C# parameter declarations (`parameter`), C# and C++ enum members (`constant`), Python `self` (`lang_var`).
- `overlay.selection` is Darkblack at full strength: alpha 0.8 to 1, `#1b1f25` to `#1d1d1b` (`hexa` `#1d1d1bcc` to `#1d1d1bff`). The selection now sits 9.1 from the canvas instead of 7.3. Every port that paints the selection changes with it: VS Code, Windows Terminal, PowerShell and fish.
- Gate 9 now requires the selection to be at least 9 from `bg`, up from 7.

## 0.10.2 — 2026-10-13

- The README is now written in Sepp's voice and points readers who want something to install to the ports table. The tokens are unchanged.
- The README ports table marks the Windows Terminal, PowerShell and Starship ports as released and links the VS Code port's Marketplace listing.

## 0.10.1 — 2026-10-13

- The preview build now escapes double quotes in the text it writes into HTML, so a value containing `"` can no longer break out of an attribute. The tokens are unchanged; the preview pages differ only where text contained a quote.

## 0.10.0 — 2026-10-13

- New `shell_roles` for PowerShell's own output, each with a `psstyle` field naming the `$PSStyle` path it colours: `error_accent` (`Formatting.ErrorAccent`), `warning`, `verbose`, `debug`, `format_accent`, `table_header` (`Formatting.TableHeader` and `Formatting.CustomTableHeaderLabel`), `directory`, `symlink` and `executable`. The existing `error` role also gains `Formatting.Error`.
- New role `shell_roles.selection_text` (`fg`) for the text inside a PSReadLine selection. PSReadLine draws a selection in one colour, so gate 2 now checks this text on the selection overlay. fish keeps its syntax colours and needs no text role.
- New role `shell_roles.progress` (`accent`, bold) for the PowerShell progress bar, `$PSStyle.Progress.Style`. PowerShell draws the finished part in reverse video, so the terminal background becomes the text on the accent.

## 0.9.0 — 2026-10-13

- **⚠️ The terminal background changes value:** `surface.bg_terminal` is now `derived.bg_deep` (`#14284c`), equal to `surface.bg`, instead of Darkblue (`#0d3174`). Darkblue is too bright to read on for hours, in a terminal as in an editor. `--sw-bg-terminal` moves with it. The token names are unchanged; terminal and shell ports rebuild.
- **⚠️ Every overlay `hex_terminal` moves with the terminal background** and now has the value of `hex`. A shell port still reads it under this name.
- Darkblue stays the frame: a terminal port puts the window frame it can colour, such as the tab row of Windows Terminal, on `surface.bg_chrome`. The handoff skill says so.
- Gate 8 now requires `bg_terminal` to equal `bg` instead of `bg_chrome`, and the canvas must stand apart from `bg_chrome` only.

## 0.8.0 — 2026-10-13

- New role `prompt_roles.time` (`fg_muted`) for a clock in the prompt, beside `duration`. The shell preview shows it.
- The README ports table links the Windows Terminal, fish and Starship ports and updates their status.

## 0.7.0 — 2026-10-09

- Every overlay gains `hex_terminal`, the recipe composited over `surface.bg_terminal`, beside `hex` and `hexa`. A shell cannot blend and paints on the terminal background, so a shell role whose colour is `overlay.<name>` reads `overlay.<name>.hex_terminal`. The README overlay table gains an "On terminal" column. `colors.css` is unchanged.
- Gate 2 now checks the overlays that `shell_roles` uses composited over `bg_terminal`, together with the text roles of the selected pager row. Roles beside a shell overlay that are a style alone or a background are not read as text.
- A shell role may only use a code or label overlay; any other overlay carries no text and fails the build.
- The handoff skill installs the package from npm instead of GitHub.

## 0.6.0 — 2026-10-07

- New `iconography` block in `tokens.json5`, a README section and `preview/05-iconography.html`. The theme recommends icon sets and ships none: Material Icon Theme for VS Code file icons, Lucide for app UI glyphs, Papirus for GTK desktops. File icons are never recoloured.

## 0.5.0 — 2026-10-07

- `syntax_tokens.extended.strong` (Markdown bold) is now `constant` plus bold. Bold alone barely shows in a monospace font.
- `syntax_tokens.extended.emphasis` (Markdown italic) is now `type` plus italic, instead of italic only.
- New role `syntax_tokens.extended.code` (`parameter`) for Markdown inline code, with scopes `markup.inline.raw` and `markup.raw.block`. It is cool, so it stays apart from the warm bold. Ports that tint inline code with `string` should switch to it.
- New role `syntax_tokens.extended.key` (`function`) for JSON and YAML keys, with scopes `support.type.property-name.json` and `entity.name.tag.yaml`. JS properties stay `fg`. Ports that colour YAML keys with `property` should switch to it.

## 0.4.0 — 2026-10-07

- **⚠️ `surface.bg_sunk` is renamed `surface.bg_chrome`** (`--sw-bg-sunk` is now `--sw-bg-chrome`) and is Darkblue (`#0d3174`), no longer a surface below the canvas. There is no alias.
- **⚠️ `derived.bg_sunk` is replaced by `derived.bg_deep`** (`#14284c`, Darkblue mixed 55 % with Darkblack). The build verifies the recipe.
- **⚠️ The editor canvas changes value:** `surface.bg` is now `derived.bg_deep` instead of Darkblue. The first check in a running VS Code showed that the editor and the terminal could not be told apart and that code on Darkblue itself was tiring to read. Every overlay `hex` moves with the canvas.
- `bg_overlay` and `bg_terminal` now equal `bg_chrome`. A standalone terminal stays on Darkblue; one embedded in an editor sits on `bg`.
- ANSI black is Darkblack (`#1d1d1b`) instead of `bg_sunk`.
- Higher overlay alphas on the deeper canvas: `selection` 60 % to 80 %, `selection_inactive` 40 % to 55 %, `line_highlight` 30 % to 35 %, `hover` 30 % to 35 %, `active` 50 % to 55 %, `diff_inserted_text` 40 % to 50 %.
- New gates: `bg` must be at least 7 (OKLab) from `bg_chrome` and `bg_terminal`; ANSI colours are checked on `bg` as well as `bg_terminal`, and on the selection recipes drawn over `bg_terminal`.

## 0.3.0 — 2026-10-06

- **⚠️ Three colours are renamed, following the sepp.med Farbtafel 2026:** `lightorange` is now `brightorange` (Bright Orange), `signalred` is now `racingred` (Racing Red), `freegreen` is now `limegreen` (Lime Green). This renames `palette.<name>.*`, `--sw-palette-<name>-*`, and `derived.signalred_on_dark` / `derived.signalred_on_dark_bright` to `derived.racingred_on_dark` / `derived.racingred_on_dark_bright`. There are no aliases.
- **⚠️ Six base colours change value:** Windblue `#008ecf`, Middleblue `#076eab`, Darkblack `#1d1d1b`, Bright Orange `#f59c00`, Racing Red `#f0191d`, Lime Green `#64b32e`. Every ladder step, overlay and ANSI colour built on them moves with them. The derived reds `#ff897b` and `#ffb4aa` and `bg_sunk` `#102d62` keep their values.
- **⚠️ The danger fill is no longer Racing Red itself:** white reaches 4.32:1 on the new red. `semantic_fill.danger.fill` is the new `derived.racingred_fill`, Racing Red mixed 90 % with Darkblack (`#db191d`, white text 5.04:1). The build verifies the recipe.
- `syntax.function` and `semantic.info` move from `windblue.60` to `windblue.50`: on the new Windblue, step 60 sits too close to the comment colour.
- `semantic.success` and ANSI green move from step 50 to `limegreen.60`, ANSI bright green from step 30 to `limegreen.40`: the lighter step of the new green sits too close to bright yellow.
- `diff_removed_text` drops from 35 % to 30 %: the brighter red took code text on the stacked span below 4.5:1.
- The Farbtafel shows no tints for Lime Green. The build still calculates its ladder, because green text on Darkblue needs the lighter steps.

## 0.2.1 — 2026-10-01

- **⚠️ `diff_inserted_text` changes colour:** from Freegreen at 25 % to Darkblack at 40 %. An editor draws the changed span on top of the inserted line, behind code; the green stack left numbers at 3.37:1. The span now darkens the line (worst code text 5.72:1).
- Both `diff_*_text` recipes are now code overlays and are gated stacked on their line recipes, for contrast and for visibility.
- New `merge_incoming_header` (Freegreen at 25 %, `fg` and `fg_muted` only), the value `diff_inserted_text` used to have, for the merge editor's incoming header.

## 0.2.0 — 2026-10-01

- Nine overlay recipes for workbench surfaces: `hover`, `active`, `scrim`, `slider`, `slider_hover`, `slider_active`, `merge_current_content`, `merge_current_header`, `stack_frame`.
- `accent_hover`, one ladder step lighter than the accent.
- Every overlay gains `hexa`, the recipe as `#rrggbbaa`, beside the composited `hex`. `colors.css` gains `--sw-overlay-<name>-hexa` and `--sw-accent-hover`.
- Every overlay must belong to exactly one class (code, label, surface, non-text), or the build fails.
- Gates: `hover` and `active` are checked on every code surface; ANSI colours are checked on the selection; `slider_active` reaches 3:1; `accent_on` is checked on `accent_hover`; new visibility minimums for hover, active, slider, the merge header and `accent_hover`.
- `hover` and `active` must darken `bg`, `bg_sunk` and `bg_overlay`: a faint lightening can pass on contrast alone. An overlay that a gate reads by name but that is not defined is reported as a failure.

## 0.1.0 — 2026-10-01

- Token foundation: brand palette with generated tint ladders, surfaces, text, borders, semantic roles, twelve core and twenty-four extended syntax slots, ANSI palette, overlay recipes, shell roles, prompt roles.
- Build with nine gates: WCAG AA text contrast on surfaces and overlays, ANSI contrast, non-text contrast, fills, distinctness, signal separation, palette integrity, overlay visibility.
- Generated `tokens.json`, `dist/tokens.js`, `colors.css` and four preview pages.
- Port handoff skill.
- README token tables generated from the tokens and checked by `npm run check`.
