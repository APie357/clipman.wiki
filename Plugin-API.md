# Plugin API

The core of the API: what `init.lua` returns, how callbacks are called, and the `clipman`
table every plugin gets. See also [[Plugin Menus and Windows]],
[[Plugin Exports and Events]] and [[Plugin Clips and Browser]].

## The plugin table

`init.lua` returns a table. Every field is optional:

```lua
return {
  name = "Game tags",          -- shown in menus and Settings (default: the folder name)
  version = "1.0",
  description = "Tag clips with a game and notes",
  api = 1,                     -- the plugin API it was written for

  settings = { ... },          -- see Settings
  menus = { ... },             -- see Menus
  toolbar = { ... },           -- see Toolbar buttons
  windows = { ... },           -- see Windows
  clip_actions = { ... },      -- see Clip actions
  badge = function(path) ... end,
  browser_filters = { ... },   -- see Browser filters

  on_clip_opened = function(clip, ctx) ... end,
  on_export_start = function(job) ... end,
  on_export_done = function(result) ... end,
  on_browser_refresh = function(paths) ... end,
}
```

Where each field is documented: [Settings](#settings) is on this page; menus, toolbar
buttons and windows are in [[Plugin Menus and Windows]]; clip actions, badges and browser
filters in [[Plugin Clips and Browser]]; the `on_…` hooks in [[Plugin Exports and Events]].

### Errors and time limits

A Lua error in a callback **stops the plugin for the rest of the session**. The error shows
in the menu bar and in **Manage plugins**, and is printed to stderr. Fix the plugin, then
use **Plugins → Reload plugins** (or *Reload* in Manage plugins). A plugin that fails to
load is listed in Manage plugins with its error.

Callbacks run on the UI thread, so they must be quick. One that runs longer than 2 seconds
is stopped, or 250 ms for a window's `draw`, `badge` and a filter's `match`. Loading `init.lua` gets
5 seconds. For anything slow, such as uploads or other programs, use
[`clipman.spawn`](#running-programs), which runs in the background and calls you back.

## The `ctx` argument

Menu items, toolbar buttons, clip actions and window `draw` functions receive a `ctx`
table:

| Field | |
|---|---|
| `ctx.screen` | `"editor"`, `"browser"` or `"other"` (file manager actions, command-line renders) |
| `ctx.clip` | the clip open in the editor, or `nil` |

### The clip

`ctx.clip` (and the first argument of `on_clip_opened`) is a snapshot taken when the
callback started:

| Field | |
|---|---|
| `path`, `name` | the clip's full path and file name |
| `duration`, `fps`, `width`, `height` | from ffprobe |
| `audio_names` | the audio tracks' names (`"Track N"` for unnamed ones) |
| `start`, `end` | the trim range, in seconds |
| `playhead` | the playhead position, in seconds |

Methods (applied once the callback returns):

| Method | |
|---|---|
| `clip:add_marker{ t = 12.5, label = "Kill", color = "#ff4040" }` | a marker on the timeline. `label` shows on hover, `color` is optional. Clicking near a marker seeks to it. |
| `clip:clear_markers()` | removes this plugin's markers |
| `clip:set_range(start, end)` | sets the trim range (ignored while exporting) |
| `clip:seek(t)` | moves the playhead |

## Settings

```lua
settings = {
  { key = "text", label = "Text", default = "", help = "Shown next to the field" },
  { key = "auto", label = "Copy every export", type = "bool", default = true },
  { key = "size", label = "Size", type = "number", default = 4, min = 1, max = 20 },
  { key = "pos", label = "Position", type = "choice", options = { "Top", "Bottom" } },
  { key = "out", label = "Upload folder", type = "folder" },
}
```

The types are `string` (the default), `bool`, `number`, `choice` and `folder`. They show on
the plugin's own tab in **Plugins → Manage plugins…**, and are saved in `settings.json` under
`plugins.<id>.values`. Read them with `clipman.settings.<key>`; missing values fall back to
`default`, or to the first option of a `choice`. New values reach the plugin when the user
clicks OK or Apply.

## The `clipman` table

| Function / field | |
|---|---|
| `clipman.version`, `clipman.api` | clipman's version and plugin API version |
| `clipman.plugin_id`, `clipman.plugin_dir` | this plugin's id and folder |
| `clipman.os` | `"linux"`, `"windows"`, `"macos"` |
| `clipman.settings` | this plugin's setting values |
| `clipman.log(...)` | prints to stderr, prefixed with the plugin id |
| `clipman.notify(text)` | shows a message in the menu bar (or the terminal for command-line renders) |
| `clipman.open(path_or_url)` | opens a folder, file or URL with the default app |
| `clipman.open_window(id)`, `clipman.close_window(id)` | |
| `clipman.clips_folder()`, `clipman.export_folder()` | the folders from Settings |
| `clipman.spawn{ ... }` | runs a program in the background (see below) |
| `clipman.meta.get/set/get_all/read_export` | see [Metadata](Plugin-Clips-and-Browser#metadata) |
| `clipman.json.encode(value, pretty?)`, `clipman.json.decode(text)` | JSON (`null` becomes `nil`) |
| `clipman.filter_escape(text)` | escapes text for an ffmpeg filter option value |

### Running programs

```lua
clipman.spawn{
  args = { "curl", "-sF", "file=@" .. path, "https://example.com/upload" },
  cwd = nil,          -- working directory (optional)
  stdin = nil,        -- text to write to its input (optional)
  on_exit = function(code, stdout, stderr)
    -- on the UI thread once it finishes; code is nil if it couldn't start
  end,
}
```

The program runs directly, without a shell, so arguments need no quoting. On Windows it
runs without a console window. `os.execute` and `io.popen` also work, but they block the
window until the program exits.
