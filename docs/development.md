# Development

This page covers building, linking and testing the plugin from a checkout.

The plugin is a Rust binary in `rust/`.

```sh
cargo test --manifest-path rust/Cargo.toml
cargo clippy --manifest-path rust/Cargo.toml --all-targets -- -D warnings
bash scripts/stage-local.sh    # build and stage bin/herdr-annotate.exe
herdr plugin link "$PWD"       # or "$PWD/lite" for the Lite variant
```

`herdr plugin link` does not run manifest build hooks, so stage the binary first. Linking also
replaces any existing `annotate` link; link the other directory to switch back. The Links add-on
has no build step: `herdr plugin link "$PWD/links"` links it as `annotate-links`.

To test a local plannotator-tui build instead of the pinned release, put it in `bin/` before
linking:

```sh
PLANNOTATOR_TUI_BIN=/path/to/plannotator-tui bash scripts/fetch-plannotator-tui.sh
```

`bash scripts/lite-regression.sh` checks the runtime against goldens recorded from the retired
Bun runtime. [Lite testing](lite-testing.md) covers what it compares and the other checks.

Before a release, run the smoke test against a disposable named Herdr session:

```sh
HERDR_SESSION=<disposable session> bash scripts/smoke.sh
```

It installs fresh, upgrades from the first shipped commit, installs Lite, swaps to Full, tries
the Links add-on, and opens the manager and review panes. Then it restores whatever was
installed.
