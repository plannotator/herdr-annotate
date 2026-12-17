# Review with plannotator-tui

This page covers what the Full install adds: review of documents, agent replies, terminal output
and code changes in a plannotator-tui pane, plus the Links add-on and the agent skill.

The review pane is [plannotator-tui](https://github.com/plannotator/plannotator-tui). Its
[Herdr page](https://github.com/plannotator/plannotator-tui/blob/main/docs/herdr.md) covers
placement, the launchers these actions run, and how the pane finds the agent's transcript. Its
[keys page](https://github.com/plannotator/plannotator-tui/blob/main/docs/keys.md) lists every
key in the pane.

## Actions

| Action | Opens | Key in [docs/keys.md](keys.md) |
|---|---|---|
| `annotate.open` | The focused pane's folder, with a file tree. | `prefix+d` |
| `annotate.last` | The agent's recent replies. | `prefix+shift+o` |
| `annotate.last-newest` | The agent's newest reply, with no picker. | `prefix+ctrl+o` |
| `annotate.terminal` | The focused pane's last 200 lines of output. | none |
| `annotate.review` | A [code review](https://github.com/plannotator/plannotator-tui/blob/main/docs/code-review.md) of the focused pane's git changes. With nothing uncommitted, the change picker. | none |
| `annotate.review-pick` | The change picker: uncommitted, unstaged or staged changes, the branch, or a recent commit. | none |
| `annotate.gate` | The same folder review as `annotate.open`, with an Approve button (`A`). | none |

`annotate.review` and `annotate.review-pick` run on macOS and Linux only. Windows Full does not
have them.

Reply review works with the agents plannotator-tui supports; see
[Agent replies](https://github.com/plannotator/plannotator-tui/blob/main/docs/agent-replies.md#supported-agents).

`E` sends your notes as the agent's next message, and `q` closes. On an agent reply, `S` sends
and closes. With `annotate.gate`, the agent gets `The user approved.` (with any notes as
non-blocking guidance) or your numbered feedback. See
[Approval gate](https://github.com/plannotator/plannotator-tui/blob/main/docs/gate.md).

To review a GitHub pull request, run `plannotator-tui herdr review 123` (or the pull request's
link) from a pane in the repository. It needs plannotator-tui on your `PATH` and a `gh` login.

## Where the pane opens

Set it in plannotator-tui's config, `~/.config/plannotator-tui/config.toml`:

```toml
[herdr]
placement = "overlay"   # overlay (full tab, default) | split | popup
```

See [Configuration](https://github.com/plannotator/plannotator-tui/blob/main/docs/config.md#herdr).

## Ctrl-click Markdown links

Annotate does not capture Ctrl-click on links by default, so `file://` links open the way Herdr
normally opens them. To send Ctrl-clicked `file://` Markdown links (`.md`, `.markdown`, `.mdx`)
to Annotate, install the Links add-on next to Full or Windows Full:

```sh
herdr plugin install plannotator/herdr-annotate/links
```

To turn it off:

```sh
herdr plugin uninstall annotate-links
```

The add-on has no binary of its own. It opens the file with the Full or Windows Full plugin's
plannotator-tui. If that is not installed, or the plugin is disabled, Ctrl-click shows a
notification that says what to install or enable.

Up to plugin 0.8.0, the Full install captured these clicks itself. From 0.9.0 it does not
([#69](https://github.com/plannotator/herdr-annotate/issues/69)). Install the Links add-on to
keep the old behavior.

## Agents that ask for a review

This repository ships a skill that tells an agent how to open a document for your review:

```sh
npx skills add plannotator/herdr-annotate --skill plannotator-tui -g
```

## Pi

After the plugin moves to 0.11.0 or later, run `plannotator-tui pi install` again, then
`/reload` in each Pi session or restart them. The new binary does not notice an older Pi
extension. See [Pi](https://github.com/plannotator/plannotator-tui/blob/main/docs/pi.md).
