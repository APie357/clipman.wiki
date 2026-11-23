# Plugin menus and windows

Everything a plugin adds to clipman's interface, apart from the browser (see
[[Plugin Clips and Browser]]). Callbacks here get a [`ctx`](Plugin-API#the-ctx-argument).

## Menus

A plugin adds its own dropdowns to the menu bar, between File and Plugins:

```lua
menus = {
  { title = "Upload", screen = "any", items = {
      { label = "Upload clip", shortcut = "Ctrl+U", screen = "editor",
        run = function(ctx) ... end },
      { separator = true },
      { label = "Services", items = {            -- a submenu
          { label = "Streamable", run = function(ctx) ... end },
          { label = "Catbox", run = function(ctx) ... end },
      } },
  } },
}
```

- An entry is an item (`label`, `run`, and optionally `shortcut` and `screen`),
  `{ separator = true }`, or a submenu (`label` plus `items`). Submenus can nest up to 4
  deep.
- `screen` (`"editor"`, `"browser"` or `"any"`, the default) picks where something shows.
  On a dropdown or submenu it applies to everything in it, unless an item sets its own. A
  dropdown or submenu with nothing to show on the current screen is hidden, and so are
  separators left at either end or doubled up.
- `shortcut` uses names like `Ctrl+Shift+B`, `Alt+ArrowRight` or `Ctrl+Comma`. Ctrl is Cmd
  on macOS. A shortcut needs Ctrl or Alt, because plain keys belong to the editor (Space,
  I, O, arrows); the exceptions are F1–F35. Clipman's own shortcuts (Ctrl+O, Ctrl+E,
  Ctrl+S, Ctrl+Shift+E, Ctrl+Comma, Ctrl+Q) win over a plugin's.
- Plugins that use the same `title` share one dropdown, with a separator between them.
- `File`, `Plugins` and `Help` are clipman's own titles; a plugin can't use them. The
  Plugins menu only has *Reload plugins* and *Open plugins folder*.

## Toolbar buttons

```lua
toolbar = {
  { label = "Tags", tooltip = "Edit this clip's tags", run = function(ctx) ... end },
}
```

These are buttons in the editor's bottom row, next to the time display.

## Windows

```lua
windows = {
  { id = "tags", title = "Clip tags", width = 360, height = nil,
    draw = function(ui, ctx) ... end },
}
```

`clipman.open_window("tags")` opens a window and `clipman.close_window("tags")` closes it
(the user can also close it with its ✖). While it's open, `draw` is called every frame.
Like egui, the UI toolkit is *immediate mode*: each frame you describe the whole window, and
widgets return what happened. Keep the window's state in Lua variables, and pass it into the
widgets and back:

```lua
local state = { name = "", loud = false }

draw = function(ui)
  ui:heading("Example")
  state.name = ui:text_edit(state.name, { hint = "Name", width = 200 })
  state.loud = ui:checkbox(state.loud, "Loud")
  if ui:button("Go") then clipman.notify("Hello " .. state.name) end
end
```

### `ui` methods

| Method | Returns |
|---|---|
| `label(text)`, `heading(text)`, `strong(text)`, `weak(text)`, `small(text)`, `monospace(text)` | |
| `error(text)`, `warn(text)`, `colored(text, "#rrggbb")` | |
| `hyperlink(url)`, `hyperlink(text, url)` | |
| `separator()`, `space(px?)` | (in a grid, `space` is an empty cell) |
| `button(text, tooltip?)`, `small_button(text)` | `true` when clicked |
| `checkbox(value, text?)` | the new value |
| `text_edit(value, { hint?, width?, multiline?, password? })` | the new text |
| `slider(value, min, max, text?)` | the new value |
| `drag_value(value, speed?, min?, max?)` | the new value |
| `combo(id, selected, { "a", "b" })` | the selected option |
| `progress(fraction, text?)`, `spinner()` | |
| `horizontal(fn)`, `vertical(fn)`, `collapsing(title, fn)`, `scroll(fn, max_height?)` | |
| `enabled(on, fn)` | (`fn`'s widgets are grayed out when `on` is false) |
| `grid(id, columns?, fn)`, `end_row()` | aligned columns: call `end_row()` after each row |
| `available_width()` | pixels |
| `copy(text)` | copies text to the clipboard |
| `repaint_after(seconds)` | draws again after that long (for animations or polling) |

Container methods call `fn` with a nested `ui`, so draw into that one:
`ui:horizontal(function(ui) ... end)`. A `ui` only works during the call that received it.
