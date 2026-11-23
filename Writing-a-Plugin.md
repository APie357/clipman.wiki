# Writing a plugin

This walks through a small but complete plugin, **Favorites**: star clips from the browser,
the editor or the file manager, see a badge on starred clips, and filter the browser to
them. It uses clip actions, a menu with a shortcut, sidecar metadata, a badge and a browser
filter. The full reference is in [[Plugin API]] and the pages it links to.

## 1. Create the folder

A plugin is a folder holding an `init.lua`. The folder name is the plugin's id (lowercase
letters, digits, `-` and `_`):

```
~/.config/clipman/plugins/favorites/init.lua        (Linux)
%APPDATA%\clipman\plugins\favorites\init.lua        (Windows)
```

**Plugins → Open plugins folder** opens the plugins folder for you.

## 2. Return a table

`init.lua` runs once when the plugin loads and returns a table describing the plugin.
Start with just the basics:

```lua
return {
  name = "Favorites",
  version = "1.0",
  api = 1,
  description = "Star clips and filter the browser to starred ones",
}
```

Use **Plugins → Reload plugins**, then **Plugins → Manage plugins…**: Favorites is listed
and turned on. If `init.lua` has a mistake, its error shows there instead.

## 3. Store data on a clip

Plugins keep data about a source clip in a sidecar file next to it
(`clip.mp4.clipman.json`); the clip itself is never rewritten. `clipman.meta.get(path)`
returns this plugin's data for a clip (or `nil`), and `clipman.meta.set(path, value)`
replaces it (`nil` removes it). Add two helpers above the `return`:

```lua
local function starred(path)
  local data = clipman.meta.get(path)  -- this plugin's data for the clip, or nil
  return data ~= nil and data.starred == true
end

local function toggle(path)
  if starred(path) then
    clipman.meta.set(path, nil)                -- removes our data
    clipman.notify("Unstarred")
  else
    clipman.meta.set(path, { starred = true })
    clipman.notify("Starred")
  end
end
```

`clipman.notify` shows a short message in the menu bar (or in the terminal when there's no
window).

## 4. Add a right-click action

Clip actions show in the right-click menu of the browser's clip cards. With
`file_manager = true` they're also added to Thunar's or Explorer's *Clipman* submenu the
next time it's written (**Settings → Regenerate right-click menu**). Add to the table:

```lua
  clip_actions = {
    { id = "toggle", label = "Star / unstar", file_manager = true,
      run = function(path, ctx) toggle(path) end },
  },
```

You can also run it from a terminal, which is handy while developing:

```sh
clipman clip.mp4 --plugin-action favorites:toggle --no-window
```

## 5. Add a menu with a shortcut

A plugin can add its own dropdown to the menu bar. `screen = "editor"` shows it only in
the editor, where `ctx.clip` is the clip that's open:

```lua
  menus = {
    { title = "Favorites", screen = "editor", items = {
      { label = "Star / unstar this clip", shortcut = "Ctrl+Shift+F",
        run = function(ctx) toggle(ctx.clip.path) end },
    } },
  },
```

Shortcuts need Ctrl or Alt (plain keys belong to the editor), and clipman's own shortcuts
win over a plugin's. See [[Plugin Menus and Windows]].

## 6. Show a badge

A badge is a short text on a clip's card in the browser. Return a string, or `nil` for no
badge:

```lua
  badge = function(path)
    if starred(path) then return "Starred" end
  end,
```

Badges aren't recomputed every frame: the browser asks when it lists its folder, and again
whenever a plugin calls `clipman.meta.set`, so starring a clip updates its badge right away.

## 7. Add a browser filter

A browser filter is a dropdown in the browser's top bar. `options` is a list (or a
function that gets the listed clips' paths and returns one), and `match` decides whether a
clip is shown for the chosen option:

```lua
  browser_filters = {
    { id = "starred", label = "Starred", options = { "Yes", "No" },
      match = function(path, option) return starred(path) == (option == "Yes") end },
  },
```

The dropdown reads *Starred: any* until an option is chosen.

## The whole plugin

```lua
-- favorites: star clips, see the star on their cards, and filter the browser.

local function starred(path)
  local data = clipman.meta.get(path)  -- this plugin's data for the clip, or nil
  return data ~= nil and data.starred == true
end

local function toggle(path)
  if starred(path) then
    clipman.meta.set(path, nil)                -- removes our data
    clipman.notify("Unstarred")
  else
    clipman.meta.set(path, { starred = true })
    clipman.notify("Starred")
  end
end

return {
  name = "Favorites",
  version = "1.0",
  api = 1,
  description = "Star clips and filter the browser to starred ones",

  -- right-click menu on browser cards (and Thunar / Explorer with file_manager)
  clip_actions = {
    { id = "toggle", label = "Star / unstar", file_manager = true,
      run = function(path, ctx) toggle(path) end },
  },

  -- a "Favorites" dropdown in the editor's menu bar
  menus = {
    { title = "Favorites", screen = "editor", items = {
      { label = "Star / unstar this clip", shortcut = "Ctrl+Shift+F",
        run = function(ctx) toggle(ctx.clip.path) end },
    } },
  },

  -- text on the card's thumbnail
  badge = function(path)
    if starred(path) then return "Starred" end
  end,

  -- a "Starred: any / Yes / No" dropdown in the browser's top bar
  browser_filters = {
    { id = "starred", label = "Starred", options = { "Yes", "No" },
      match = function(path, option) return starred(path) == (option == "Yes") end },
  },
}
```

## Tips

- **Errors stop the plugin** for the session (the error shows in the menu bar and in
  Manage plugins). Fix it and use **Plugins → Reload plugins**.
- **Keep callbacks quick.** They run on the UI thread: over 2 seconds (250 ms for `draw`,
  `badge` and `match`) and the plugin is stopped. Use
  [`clipman.spawn`](Plugin-API#running-programs) for slow work such as uploads.
- `clipman.log(...)` prints to stderr, and `CLIPMAN_DEBUG=1` prints every ffmpeg command.
- Split bigger plugins into modules: `require("name")` loads `name.lua` from the plugin's
  folder.

## Next steps

- [[Plugin Menus and Windows]]: open your own window with text fields, checkboxes and
  buttons.
- [[Plugin Exports and Events]]: add a watermark or metadata to every export, or do
  something after an export finishes.
- The [example plugins](https://github.com/APie357/clipman/tree/main/examples/plugins):
  `game-tags`, `bookmarks`, `watermark` and `copy-after-export`.
