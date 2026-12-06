---
name: plainroot-keybindings
description: Design, implement and verify configurable keyboard shortcuts, logical modifiers, command routing and focus navigation for Plainroot applications.
---

# Plainroot Keybindings

Use this skill for native Plainroot consumer input design and implementation. Coordinate with the other input skills and [Modeler design bible](https://github.com/LineageWorks/plainroot-docs/blob/main/plainroot-modeler-design-bible.md) for Modeler-specific decisions. Generalize only after consumer evidence.

## Shared input contract

Inspect the consumer's existing command, focus, event and configuration APIs and the installed Plainroot UI/Toolkit versions before proposing changes. Use existing public interfaces where supported; do not invent APIs. Route all input through the same named application commands, enabled-state checks, validation and undo transactions. Keep navigation and presentation state separate from document mutations. Never silently save, discard, approve or commit edits on input-mode changes. Use native Wayland delivery; do not bypass compositor ownership with raw device access. Preserve keyboard and accessible named controls for every primary action. Localize names, tooltips and announcements using the consumer localization skill. Record unsupported capabilities and test actual installed builds; synthetic tests do not establish physical-device acceptance.
## Keyboard policy
- Inventory existing application, Toolkit, text editing and compositor bindings before assigning shortcuts. Use stable command IDs and scoped dispatch (application, window, active control, modal). Prefer existing reconfigurable shortcut infrastructure. Resolve collisions explicitly; never silently replace existing bindings.
- Logical Command modifier is configurable; do not assume it is Super, Ctrl or Alt. On Wayland verify compositor-reserved bindings and physical mapping. Modeler requests Command+1/2/3 for Workbench/Focus/Adaptive; existing Ctrl+1/2 pane toggles must remain reachable or receive an explicitly approved migration. Document previous/next commands need discoverable configurable keyboard equivalents; no default chord is approved yet.
- Keep conventional existing file/history shortcuts, Escape cancellation, Tab/Shift+Tab traversal and region navigation where supported (Modeler F6/Shift+F6). Do not intercept text entry, IME composition, editing shortcuts or modal focus. Distinguish key press/release and repeat; prevent repeated destructive commits. Respect keyboard layout and accessibility settings.
- Show shortcuts in menus, tooltips and accessible command descriptions; reflect remapping. Mutually exclusive workspace icon group exposes names, selected state and keyboard focus. Ensure focus restoration when panes collapse, menus close, documents switch or objects are deleted.
- Verify keyboard-only create/connect/edit/review/undo, disabled commands, conflict handling, focus scopes, repeat, non-Latin layouts, IME, RTL and compositor-reserved chords. Test native delivery and record physical modifier mappings.

## Toolkit implementation baseline
Use existing `plainroot_toolkit_application_set_shortcuts_v1`, `plainroot_toolkit_window_set_shortcuts_v1`, `plainroot_toolkit_window_set_modal_shortcuts_v1`, `plainroot_toolkit_shortcut_parse_v1` and `plainroot_toolkit_shortcut_format_v1` where available. Inspect installed headers. V1 rejects duplicate action IDs and chords within a scope; unclaimed modal chords fall through. Showcase `shortcut_bindings.cpp` demonstrates bounded configuration and reload; do not copy it into each consumer. Shared configuration helpers, logical Command resolution, lookup and diagnostics are proposed in the [Toolkit roadmap](https://github.com/LineageWorks/plainroot-docs/blob/main/plainroot-toolkit-roadmap.md), not shipped APIs. Keep application commands independent of keyboard delivery; gestures and buttons call the same commands.

### Existing consumer reference
Inspect [Billiards Manager](https://github.com/LineageWorks/plainroot-billiards) `src/shortcut_config.cpp`, `src/application_shortcuts.cpp`, `examples/shortcuts.lua` and `tests/shortcut_config_test.cpp` alongside Showcase. Reuse its bounded configuration, defaults, partial overrides and transactional reload patterns. Preserve existing flat Lua action-key/chord tables and XDG paths; do not require a nested schema migration. Extract shared helpers and migrate both consumers with compatibility tests before extending Modeler. Existing test source is evidence of coverage, not a new passing test run.
