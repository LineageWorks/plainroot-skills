---
name: plainroot-script-integration
description: Integrate or extend plainroot-scripts helpers in a consumer Justfile or Bash wrapper when multiple Plainroot projects share the same development operation.
---

# Plainroot Script Integration

Keep user-facing recipe names in the consuming project. Use `plainroot-scripts`
for mechanics that share the same contract across projects. Project lists,
dependency precedence, daemon choices, build and stage defaults, and
application-specific behavior belong to the consumer.

## Call the shared code

- Resolve `PLAINROOT_SCRIPTS_ROOT` relative to the consumer's root when it is a
  relative path. Desktop defaults to its pinned `plainroot-scripts/`
  submodule. Games defaults to a sibling checkout. Match the consumer's
  wrapper so commands work from any caller directory.
- Execute standalone commands under `bin/` with argument arrays or quoted
  `"$@"`. Preserve exit status and keep diagnostics on stderr when stdout
  has a documented JSON format.
- Source `lib/meson.sh` in Bash. Use
  `plainroot_meson_ninja_tree_ready BUILD_DIR` for a cheap readiness check.
  `plainroot_meson_first_unconfigured_project BUILD_ROOT PROJECT...` returns
  1 and names the first missing tree, or returns 0 with empty output.
- Use `plainroot_meson_configure SOURCE_DIR BUILD_DIR [MESON_OPTION ...]`
  for an explicit configure or reconfigure action. It writes build
  artifacts. The consumer decides when to call it and invokes compilation
  separately. Keep planning, help, and test listing read-only.

Check both normal entry points and the shared script's direct use when
changing a contract. Run `just test` in `plainroot-scripts` for its disposable
Meson and locale fixtures. For a consumer, verify its focused recipe against an
existing build and confirm that path overrides and arguments with spaces
still work.
