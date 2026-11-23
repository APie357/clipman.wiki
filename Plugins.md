# Plugins

Plugins add features to clipman without changing clipman itself. They're written in
[Lua 5.4](https://www.lua.org/manual/5.4/), which is built into clipman, so there's nothing
extra to install. A plugin can:

- add their own dropdown menus to the menu bar (with keyboard shortcuts) and buttons to
  the editor
- open its own windows, drawn with clipman's UI toolkit
- store metadata on source clips and add it to exported clips
- add ffmpeg filters and options to exports
- react to events: a clip opened, an export started or finished, the browser refreshed
- add markers to the editor's timeline and set the trim range
- declare settings, which get their own tab in **Plugins → Manage plugins…**
- show badges on the browser's clip cards and add right-click actions, also to Thunar's or
  Explorer's menu
- add filters to the browser (e.g. by a tag the plugin stores)

Working examples are in [`examples/plugins`](https://github.com/APie357/clipman/tree/main/examples/plugins):

| Plugin | Shows |
|---|---|
| `game-tags` | a window, sidecar metadata, badges, a browser filter, export metadata and a title tag, settings |
| `bookmarks` | its own dropdown menu, timeline markers, setting the range, shortcuts, `on_clip_opened` |
| `watermark` | an ffmpeg video filter (`drawtext`), choice and number settings |
| `copy-after-export` | `on_export_done`, running a program, a file manager action |

| Page | Covers |
|---|---|
| [[Writing a Plugin]] | a step-by-step first plugin |
| [[Plugin API]] | the plugin table, errors and time limits, `ctx` and the clip, settings, the `clipman` table, running programs |
| [[Plugin Menus and Windows]] | menu bar dropdowns, editor buttons, windows and their widgets |
| [[Plugin Exports and Events]] | event hooks, adding filters, ffmpeg options and metadata to exports |
| [[Plugin Clips and Browser]] | sidecar metadata, right-click actions, badges, browser filters |

The same reference is in [`docs/plugins.md`](https://github.com/APie357/clipman/blob/main/docs/plugins.md) in the
repository, which always matches the code on `main`.

## Installing a plugin

Each plugin is a folder holding an `init.lua`:

```
~/.config/clipman/plugins/<id>/init.lua        (Linux)
%APPDATA%\clipman\plugins\<id>\init.lua        (Windows)
```

The folder name is the plugin's id. It may only contain lowercase letters, digits, `-` and
`_`. **Plugins → Open plugins folder** opens the folder. After adding or editing a plugin,
use **Plugins → Reload plugins**. **Plugins → Manage plugins…** (also a button in Settings)
lists the installed plugins: turn them on or off there, and each plugin with settings gets
its own tab. `clipman --no-plugins` starts without any plugins.

> Plugins run with your permissions, like a shell script or a Neovim config: they get the
> whole Lua standard library (`io`, `os`), and they can run programs. Only install plugins
> you trust.

`require("name")` loads `name.lua` from the plugin's folder, so larger plugins can be split
into modules.

## Managing plugins

- **Plugins → Manage plugins…** (or *Manage plugins…* in Settings): an *Installed* tab to
  turn plugins on or off (with *Apply* or *OK*), plus a tab for each plugin that has
  settings.
- **Plugins → Reload plugins** loads every plugin again from disk. Their windows close.
- A plugin that hits an error is stopped for the session; the error shows in the menu bar
  and in Manage plugins. Reload after fixing it.

## Plugin API versions

`api = 1` is the current version. A plugin that asks for a newer API than this clipman has
isn't loaded, and Manage plugins says to update clipman. New fields and functions can be added
within a version. Changes that break plugins get a new version number.
