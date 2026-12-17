# Install

This page covers the requirements, what each install downloads, and Windows.

## Requirements

- Herdr 0.8.0 or later. Windows Full needs 0.9.0 or later.
- macOS, Linux or Windows.
- On Linux, `wl-clipboard`, `xclip` or `xsel` for clipboard access. macOS uses `pbcopy` and
  `pbpaste`; Windows uses PowerShell.

There is no runtime to install. Every install downloads a small prebuilt `herdr-annotate` binary
and checks its SHA-256 checksum. Full and Windows Full also download the pinned plannotator-tui
release and check it the same way. If that download fails, the install still succeeds, the
annotation tools still work, and review is unavailable until you install again.

## Install, swap and update

```sh
herdr plugin install plannotator/herdr-annotate                # Full
herdr plugin install plannotator/herdr-annotate/lite           # Lite
herdr plugin install plannotator/herdr-annotate/windows-full   # Windows Full
herdr plugin install plannotator/herdr-annotate/links          # Links add-on
```

Full, Lite and Windows Full share the plugin id `annotate`. Installing one replaces another,
and your saved annotations and archives stay. Links has its own id, `annotate-links`.

An install stays on the commit it came from. Run the same command again to move to the current
release.

After you install, bind the keys: see [Keys](keys.md).

## Windows

Native Herdr plugin support on Windows is a preview.

- On Herdr 0.8.x, install Lite.
- On Herdr 0.9.0 or later, install Windows Full for document and reply review. It starts
  plannotator-tui directly, with no launcher between Herdr and the TUI, and shares the same
  annotation runtime as Lite and Full. Code review is not available on Windows.
- The root Full install also installs on Windows, but gives you only the annotation tools.

The pane and path handling were checked on Windows 11 x86_64
([#49](https://github.com/plannotator/herdr-annotate/pull/49)). Native ARM64 is untested.
Report results on [#43](https://github.com/plannotator/herdr-annotate/issues/43).

The keys, the config check and the reload work the same way on Windows.
