![Herdr Annotate](assets/herdr-annotate.webp)

# herdr-annotate

Herdr Annotate is a [Herdr](https://github.com/herdrdev/herdr) plugin. You comment on text in any
pane, then send the comments to the agent in that pane. The Full install also bundles
[plannotator-tui](https://github.com/plannotator/plannotator-tui) to review documents, agent
replies and code changes in a pane.

Demos: [Full](https://x.com/plannotator/status/2093419561077154287) ·
[Lite](https://x.com/plannotator/status/2092757422322627008)

## Install

You need Herdr 0.8.0 or later.

```sh
herdr plugin install plannotator/herdr-annotate
```

Herdr plugins cannot bind keys, so copy the bindings in [docs/keys.md](docs/keys.md) into
Herdr's config. Then check and reload it:

```sh
herdr config check
herdr server reload-config
```

On Linux, install `wl-clipboard`, `xclip` or `xsel` for clipboard access. To update, run the
install command again. See [Install](docs/install.md) for platforms and Windows.

## Keys

`prefix` is `Ctrl+B` unless you changed it.

| Key | Does |
|---|---|
| `prefix+a` | Comment on the selected text. `Ctrl+S` saves. |
| `prefix+m` | Manage annotations: jump to the source pane, edit, copy, archive. |
| `prefix+shift+a` | Copy all annotations as Markdown. |
| `prefix+ctrl+a` | Copy all annotations, then archive them. |
| `prefix+ctrl+v` | Paste all annotations into the agent's prompt without sending, then archive them. |
| `prefix+ctrl+s` | Send all annotations as the agent's next message, then archive them. |
| `prefix+d` | Full: review the documents in this folder. |
| `prefix+shift+o` | Full: review the agent's recent replies. |
| `prefix+ctrl+o` | Full: review the agent's newest reply. |

Terminal output review, code review and the approval gate are actions with no key. Bind them as
shown in [docs/keys.md](docs/keys.md#actions-with-no-key).

## Variants

Every variant except Links has the plugin id `annotate`, so installing one replaces another.

- **Full**, `plannotator/herdr-annotate`: annotations and plannotator-tui review. Review runs on
  macOS and Linux; on Windows this install gives you annotations only.
- **Lite**, `plannotator/herdr-annotate/lite`: annotations only.
- **Windows Full** (preview), `plannotator/herdr-annotate/windows-full`: Full on Windows. Needs
  Herdr 0.9.0 or later. No code review.
- **Links**, `plannotator/herdr-annotate/links`: an add-on that opens a Ctrl-clicked
  `file://…md` link in Annotate. Needs Full or Windows Full.

## Configure

[Keys](docs/keys.md) · [Annotations](docs/annotations.md) · [Review](docs/review.md) ·
[Selection, remote and Neovim](docs/selection.md) · [Install](docs/install.md) ·
[Development](docs/development.md)

## plannotator-tui

The review pane is plannotator-tui, which also runs on its own outside Herdr. Its
[Herdr page](https://github.com/plannotator/plannotator-tui/blob/main/docs/herdr.md) covers
placement, the launchers and how it finds the agent's transcript. See also its
[keys](https://github.com/plannotator/plannotator-tui/blob/main/docs/keys.md) and
[configuration](https://github.com/plannotator/plannotator-tui/blob/main/docs/config.md).

## License

MIT
