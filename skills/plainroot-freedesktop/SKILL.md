---
name: plainroot-freedesktop
description: Implement and verify Freedesktop.org interoperability, XDG directories, desktop entries, MIME associations, icons, D-Bus desktop services, portals and desktop integration in Plainroot projects.
---

# Plainroot Freedesktop

Use when implementing or reviewing Linux desktop integration, installation, discovery, file associations, user directories, desktop services or interoperable application behavior. Do not load for unrelated algorithms or ordinary UI layout. Follow the applicable published specification, not a single desktop environment's conventions.

## Workflow
1. Identify the applicable specification and version. Read the authoritative current text before implementation; distinguish normative requirements, optional capabilities, drafts and implementation conventions. Record version and source in design/test notes. If unavailable, disclose and defer uncertain requirements.
2. Inspect existing Plainroot APIs, helpers, packaging and consumer behavior; reuse supported contracts rather than duplicating parsers or inventing APIs. Check installed versions.
3. Preserve user choices, portability, capability detection and graceful fallback. Keep compositor-specific adapters separate from standard interfaces. Do not claim compatibility without tests.
4. Test staged installation and runtime behavior in isolated XDG directories, then applicable desktop environments. Record actual commands/results and limitations.

## Standards reference map
- [Specification index](https://specifications.freedesktop.org/)
- [Base Directory](https://specifications.freedesktop.org/basedir/latest/): data, config, state, cache, runtime and search order.
- [xdg-user-dirs](https://wiki.freedesktop.org/Software/xdg-user-dirs/): localized user folders including Templates.
- [Desktop Entry](https://specifications.freedesktop.org/desktop-entry-spec/latest/), [Menu](https://specifications.freedesktop.org/menu-spec/latest/): launchers, actions and categories.
- [Shared MIME-info](https://specifications.freedesktop.org/shared-mime-info/latest/), [MIME Applications Associations](https://specifications.freedesktop.org/mime-apps-spec/latest/): identification and handlers.
- [Icon Theme](https://specifications.freedesktop.org/icon-theme-spec/latest/), [Icon Naming](https://specifications.freedesktop.org/icon-naming-spec/latest/), [Thumbnail Managing](https://specifications.freedesktop.org/thumbnail-spec/latest/): artwork discovery and thumbnail cache.
- [Trash](https://specifications.freedesktop.org/trash-spec/latest/): recoverable deletion.
- [D-Bus](https://dbus.freedesktop.org/doc/dbus-specification.html), [Desktop Notifications](https://specifications.freedesktop.org/notification-spec/latest/), [File Manager D-Bus interface](https://www.freedesktop.org/wiki/Specifications/file-manager-interface/), [XDG Desktop Portal](https://flatpak.github.io/xdg-desktop-portal/docs/): standardized services and mediated access.
- [Wayland protocols](https://wayland.app/protocols/) is a useful protocol index, not a substitute for upstream protocol XML and compositor capability checks. Verify upstream sources and stability.

## Filesystem and templates
Respect absolute XDG base paths, defaults for unset/empty variables, ordered search and specification-specific precedence. Data is durable, config preferences, state persistent nonportable history, cache rebuildable, runtime private ephemeral IPC. Respect runtime ownership/mode/lifetime; do not silently use shared temporary directories. Resolve user directories through existing safe helpers; never source arbitrary configuration as shell. Respect disabled Templates (HOME sentinel), localized paths, permissions and missing directories; never scan HOME as fallback. Preserve ordinary file templates. Structured manifests, parameters and categories are Plainroot extensions, not Freedesktop formats. See [template proposal](https://github.com/LineageWorks/plainroot-docs/blob/main/plainroot-template-infrastructure-proposal.md). Keep user files separate from package-owned files.

## Registration and services
Validate desktop entry syntax, stable IDs, Exec field codes/escaping, localized strings, standard categories, icon names and MIME declarations. Do not treat Exec as arbitrary shell. Respect user default associations; install MIME definitions and icons using appropriate packaging/cache mechanisms, not by overwriting user preferences. Use standard icon lookup/inheritance and thumbnail invalidation; coordinate artwork skill. Follow trash semantics including mount-specific behavior and restore metadata; do not silently permanently delete. Use standard D-Bus names/interfaces/signatures where applicable, validate ownership and errors, respect portal consent and cancellation, handle absent services. Do not bypass compositor or portal security. Distinguish Plainroot extensions with namespaced identifiers and documented fallback.

## Acceptance
Test unset/empty/relative XDG variables, custom/localized/disabled user directories, search precedence, permissions, symlinks and untrusted paths, staged install/uninstall, desktop entry validation (desktop-file-validate where available), MIME recognition/default preservation, icon lookup, service absence, portal cancellation, localization and applicable cross-desktop behavior. Do not claim tests passed merely because test source exists. Coordinate plainroot-consumer-localization, plainroot-artwork-integration and relevant input skills when needed. Keep project-specific integration instructions in owning repository.
