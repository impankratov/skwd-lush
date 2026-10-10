# skwd-lush

Neovim colorscheme built on [lush.nvim](https://github.com/rktjmp/lush.nvim), driven by the
matugen / skwd-wall-v2 palette. Derived from pywal-lush (MIT).

## The ladder

`~/.cache/skwd-wall-v2/colors` is the single input: 16 hex lines in ANSI-terminal order,
`#`-comment and blank lines skipped. The index-to-material-role mapping is load-bearing and
documented at the top of `lua/lush_theme/skwd.lua` - read it there before touching tokens.

`lua/lush_theme/palette.lua` exposes `color0..15` plus semantic aliases through the public
`lush_theme.palette` module. It returns `{}` when the feed holds fewer than 16 valid lines, so
consumers (e.g. `web-devicons.lua`, which reads `color0/7/8/15`) tolerate missing keys.

Three modules parse the feed independently - `lush_theme/skwd.lua`, `lush_theme/palette.lua`,
`lualine/themes/skwd.lua`. Change the feed shape in all three together.

## Layout

- `colors/skwd-lush.lua` - `:colorscheme skwd-lush` entry. Warns and returns (keeping the current
  scheme) when the feed file is absent. Sets `g:colors_name = "skwd"`, clears cached
  `lush_theme.skwd`, then `require("lush")(theme)`.
- `lua/lush_theme/skwd.lua` - the lush spec: every highlight group.
- `lua/lush_theme/skwd_watch.lua` - optional feed watcher (off by default).
- `lua/skwd-lush.lua` - `setup({ live_reload })` / `config()` / `is_live_reload_enabled()`.
- `lua/lualine/themes/skwd.lua` - lualine theme from explicit colors. lualine resolves its theme
  once at `setup()` and has no `ColorScheme` hook, so group links would freeze there.

## Highlight groups

The lush spec reads `Group { fg = token, bg = token, gui = "bold" }`; a bare group name links it.
Treesitter captures use `sym"@..."`. Plugin groups sit in labeled sections after the core groups;
reuse a theme token or link another group rather than a raw hex.

A linked group inherits the whole definition. When the target carries a background you want gone,
override it - `SnacksPickerDir { NonText, bg = "NONE" }` drops `NonText`'s `bg = surface` so picker
rows stay translucent. `Comment` is italic; linking to it inherits the italic.

Plugins register their highlights with `default = true`, so a group defined here wins.

## Live reload

`require("skwd-lush").setup({ live_reload = true })` before `:colorscheme` starts `skwd_watch`,
which re-sources on any feed write (apply and hover-preview alike). It is off by default: without
it nvim leans on the SIGUSR1 that skwd-wall sends on apply only.

`fs_event` callbacks run in a fast event context where `:colorscheme` and most API calls are
forbidden (E5560) - defer with `vim.schedule`. Each reload is gated on a complete 16-line ladder
and retried (~40 x 50ms) so a partial render burst fails soft instead of reaching `hsl(nil)`.

## Verify

No test suite or CI. Load it in nvim with `~/.cache/skwd-wall-v2/colors` holding 16 hex lines, then
`:colorscheme skwd-lush`. Inspect a group with
`:lua =vim.api.nvim_get_hl(0, { name = "...", link = true })`.

## Commits

Conventional commits, lowercase, imperative: `feat:`, `fix:`, `chore:`. Scope optional.

## Install / update

Installed with `vim.pack`; the pinned revision lives in the consuming config's
`nvim-pack-lock.json`, not in this repo. After pushing a theme change, bump that lock file, then
reinstall with `vim.pack.del({ "skwd-lush" }, { force = true })` followed by
`vim.pack.add({ "https://github.com/impankratov/skwd-lush" })` - a plain `vim.pack.update` can
stall on a dirty checkout.
