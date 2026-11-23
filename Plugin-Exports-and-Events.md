# Plugin exports and events

Hooks that run when things happen, and how a plugin changes what an export produces.

## Events

| Hook | Called |
|---|---|
| `on_clip_opened(clip, ctx)` | when the editor opens a clip |
| `on_export_start(job)` | before an export starts (editor, command line, file manager). See below. |
| `on_export_done(result)` | after each export: `{ ok, path, size, error, source, job }` (`path` and `size` when `ok`, `error` otherwise) |
| `on_browser_refresh(paths)` | when the browser lists its folder: a list of clip paths |

A window that closes after exporting (an editor opened from the file manager, or a render
progress window) waits until plugins have finished their `clipman.spawn` processes and
closed their windows.

## Adding to exports

`on_export_start(job)` gets:

| Field | |
|---|---|
| `src`, `dst` | source and output paths |
| `kind` | `"compress"` (re-encodes) or `"original"` (a preset without limits: stream copy) |
| `preset` | `{ id, type, name, height, fps, max_mb, suffix }` (`height` / `fps` 0 = the clip's) |
| `start`, `end` | the range in seconds (`nil` = the clip's start / end) |
| `tracks`, `denoise` | 1-based audio track numbers, as in `--audio` |

It returns `nil` (nothing to add) or a table:

| Field | |
|---|---|
| `vf` | a video filter chain, applied after clipman's scaling (compress only) |
| `af` | an audio filter chain, applied after the track mix and noise suppression |
| `output_args` | a list of extra ffmpeg output options, e.g. `{ "-x264-params", "aq-mode=3" }`. They go into every pass. |
| `meta` | any Lua value. It's stored in the export's `clipman` tag as `plugins.<id>`. |
| `tags` | `{ title = "…", artist = "…" }`: plain container tags. `clipman` and `comment` are clipman's own. |
| `cancel` | a reason: the export doesn't start, and the reason is shown |

Notes:

- Filters from several plugins are chained in plugin order (alphabetical by id).
- A preset without limits (*Source*) copies the video without re-encoding, so filters can't apply. A plugin
  that returns `vf` or `af` for an `"original"` job makes the export fail with a message, so
  check `job.kind`.
- Arguments go to ffmpeg as separate arguments, never through a shell. To put text into a
  filter option (such as drawtext's `text=`), escape it with `clipman.filter_escape(text)`.
- `CLIPMAN_DEBUG=1 clipman …` prints every ffmpeg command.
