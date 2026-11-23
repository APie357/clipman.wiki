# Plugin clips and browser

Data a plugin keeps about clips, and how it shows up in the clip browser and the file
manager.

## Metadata

**Source clips**: plugins store data in a sidecar file next to the clip
(`Replay_….mp4.clipman.json`). The recording itself is never rewritten. Each plugin has its
own namespace in it:

```lua
clipman.meta.set(path, { game = "Minecraft" })  -- replaces this plugin's data (nil removes it)
local t = clipman.meta.get(path)           -- this plugin's data, or nil
local all = clipman.meta.get_all(path)     -- every plugin's data, by plugin id
```

The sidecar is deleted once no plugin has data in it. The browser doesn't show sidecars.
Moving a clip outside clipman leaves its sidecar behind.

**Exported clips** carry clipman's `clipman` JSON tag. That's where `meta` from
`on_export_start` ends up, under `plugins`:

```lua
local m = clipman.meta.read_export(path)  -- the whole tag as a table, or nil
print(m.source.name, m.plugins["game-tags"].game)
```

## Clip actions

```lua
clip_actions = {
  { id = "copy", label = "Copy to clipboard", file_manager = true,
    run = function(path, ctx) ... end },
}
```

Clip actions show in the right-click menu of the browser's clip cards. With
`file_manager = true`, they're also added to Thunar's (Linux) or Explorer's (Windows)
*Clipman* submenu the next time it's written: **Settings → Regenerate right-click menu**, or
`clipman --write-menu`. Those entries run `clipman FILE… --plugin-action <plugin>:<id>`,
once per selected file. That opens a small window that shows the plugin's windows, if it
opens any, and closes itself when the plugin is done. From a terminal, or with
`--no-window`, it runs without a window. `id` follows the same rules as plugin ids.

## Badges

```lua
badge = function(path)
  local t = clipman.meta.get(path)
  return t and t.game  -- a short text, or nil for none
end
```

Badges show on the clip's card in the browser. They're computed once per refresh (a few
clips per frame), not every frame, and again after any plugin calls `clipman.meta.set`.

## Browser filters

```lua
browser_filters = {
  { id = "game", label = "Game",
    options = function(paths) return { "Minecraft", "CS2" } end,  -- or a list: { "Minecraft", "CS2" }
    match = function(path, option) return (clipman.meta.get(path) or {}).game == option end },
}
```

Each filter is a dropdown in the browser's top bar, next to the text filter: *Any*, then
the options. When an option is chosen, only clips for which `match(path, option)` returns
true are shown (together with the text filter and other plugins' filters). `options` is
either a list or a function that gets the paths of the listed clips, so it can offer only
what's there. Duplicates and empty strings are dropped.

Like badges, options and matches are worked out when the browser lists its folder and
again after a plugin writes metadata with `clipman.meta.set`, not every frame. `match` is
called for every listed clip at once, so keep it quick (read the sidecar, compare).
A plugin that stops lets every clip through its filters, and its dropdowns go away.
