# Keys

This page has the key bindings to paste into Herdr's config, the actions with no key, and the
keys inside the comment editor and the manager.

Herdr plugins cannot declare keys, so you bind them in Herdr's `config.toml`. These keys are
free in Herdr's defaults. If you changed your keys, check for clashes with
`herdr --default-config` and your own config. After you edit the file, run `herdr config check`
and `herdr server reload-config`.

On a remote server, bind the keys in the server's config. See
[Remote sessions](selection.md#remote-sessions).

## Bindings

Lite uses only the first six.

```toml
# Terminal annotations
[[keys.command]]
key = "prefix+a"
type = "plugin_action"
command = "annotate.capture"
description = "annotate text"

[[keys.command]]
key = "prefix+shift+a"
type = "plugin_action"
command = "annotate.copy-context"
description = "copy annotations as context"

[[keys.command]]
key = "prefix+ctrl+a"
type = "plugin_action"
command = "annotate.copy-archive"
description = "copy annotations as context and archive them"

[[keys.command]]
key = "prefix+ctrl+v"
type = "plugin_action"
command = "annotate.paste-archive"
description = "paste annotations into the agent's prompt and archive them"

[[keys.command]]
key = "prefix+ctrl+s"
type = "plugin_action"
command = "annotate.send-archive"
description = "send annotations to the agent and archive them"

[[keys.command]]
key = "prefix+m"
type = "plugin_action"
command = "annotate.manage"
description = "manage annotations"

# Review with plannotator-tui (Full and Windows Full)
[[keys.command]]
key = "prefix+d"
type = "plugin_action"
command = "annotate.open"
description = "review documents in this folder"

[[keys.command]]
key = "prefix+shift+o"
type = "plugin_action"
command = "annotate.last"
description = "review the agent's last reply"

[[keys.command]]
key = "prefix+ctrl+o"
type = "plugin_action"
command = "annotate.last-newest"
description = "review the agent's newest reply"
```

## Actions with no key

These come with Full and Windows Full. Bind the ones you want. The keys below are suggestions
that are free in Herdr's defaults.

| Action | Opens | Suggested key |
|---|---|---|
| `annotate.terminal` | The focused pane's last 200 lines of output. | `prefix+t` |
| `annotate.review` | A code review of the focused pane's git changes. macOS and Linux only. | `prefix+ctrl+r` |
| `annotate.review-pick` | The change picker for that repository. macOS and Linux only. | `prefix+ctrl+p` |
| `annotate.gate` | The same folder review as `annotate.open`, with an Approve button. | `prefix+ctrl+d` |

Each one takes the same shape:

```toml
[[keys.command]]
key = "prefix+t"
type = "plugin_action"
command = "annotate.terminal"
description = "review this pane's recent output"
```

## Comment editor

The editor opens in a popup when you press `prefix+a`, or `e` in the manager.

| Key | Does |
|---|---|
| `Ctrl+S` | Save. |
| `Esc`, `Ctrl+C` | Cancel. |
| `Enter` | New line. |
| `Ctrl+A` `Ctrl+E`, `Cmd+←` `Cmd+→` | Line start or end. |
| `Alt+B` `Alt+F`, `Alt+←` `Alt+→`, `Ctrl+←` `Ctrl+→` | Jump by word. |
| `Ctrl+W`, `Alt+Backspace` | Delete the previous word. |
| `Ctrl+U` | Delete to the start of the line. |

## Manager

`prefix+m` opens the manager. It lists annotations oldest first.

| Key | Does |
|---|---|
| `j` `k`, `↓` `↑` | Move. |
| `Enter` | Focus the pane the annotation came from, and close. |
| `e` | Edit the comment. |
| `y` | Copy the selected annotation. |
| `c` | Copy all. |
| `C` | Copy all, then archive them. |
| `d` | Delete the selected annotation. |
| `D` `D` | Clear all active annotations. |
| `r` | Reload. |
| `Tab` | Switch to the archives. |
| `q`, `Esc`, `Ctrl+C` | Close. `Esc` first cancels a pending `D` or `d`. |

In the archives:

| Key | Does |
|---|---|
| `y` | Copy the selected archive. |
| `u` | Restore it to the active list. |
| `d` `d` | Delete it for good. |
| `r` | Reload. |
| `Tab` | Back to the active list. |

For what happens when you copy, jump or edit, see [Annotations](annotations.md).
