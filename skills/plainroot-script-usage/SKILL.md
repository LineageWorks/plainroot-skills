---
name: plainroot-script-usage
description: Choose and run Plainroot development scripts for focused Meson tests and localized runs, preserving the consumer project's build and runtime environment.
---

# Plainroot Script Usage

Use the owning project's Just recipe when it has one. Inspect `just --list`
and `just --show RECIPE` from that project before running a recipe that might
prepare a build, refresh a stage, or start a session.

Desktop uses its pinned `plainroot-scripts/` submodule. Games uses the
sibling `../plainroot-scripts` checkout. Set `PLAINROOT_SCRIPTS_ROOT` to use
a reviewed checkout elsewhere. Read that checkout's README for its command contracts.
For automation, record the exact revision and use a pinned checkout.

## Test from an existing build

In Desktop, use the wrappers that set the workspace library paths.

```sh
just test-list plainroot-core --json
just test-project plainroot-core 'C logging API'
```

For a separate project, use the shared executable after preparing that
project's runtime dependencies. Pass the actual Meson Ninja build directory.

```sh
../plainroot-scripts/bin/meson-tests --list ./build --json
../plainroot-scripts/bin/meson-tests ./build 'test name with spaces'
```

Listing reads Meson metadata. Running uses `--no-rebuild` and returns Meson's
status. Read the logs under the selected build directory's `meson-logs/`.
A missing build is an input error for this runner. Use the owning build
recipe when the task calls for preparing it.

## Check a hidden debug window

For a blank capture in nested Hyprland, first confirm that the Wayland
socket and Hyprland instance identify the private debug session. Match
the window's monitor and workspace in `hyprctl -j clients` to the
monitor's active workspace in `hyprctl -j monitors`. If they differ,
activate the window's workspace inside the nested compositor and check
that a frame presents before tuning renderer options. Keep the host's
special workspace hidden.

## Run with a specific locale

Prefer a consumer's locale selector, such as `just --set locale ar run-about`
in Desktop. For an already runnable executable, call the shared launcher
with a locale, a catalog directory, the executable, and its arguments.

```sh
../plainroot-scripts/bin/run-localized he ./build/po ./build/plainroot-about
```

The selectors are `system`, `en`, `de`, `ru`, `ar`, and `he`. Pass
`system` to keep the session locale and an empty directory argument to
inherit the catalog location. Verify the requested system locale is
available for the actual UI check.
