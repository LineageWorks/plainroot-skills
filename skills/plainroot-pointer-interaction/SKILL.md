---
name: plainroot-pointer-interaction
description: Design, implement and verify mouse clicks, pointer movement, hover, selection, drag and contextual actions in Plainroot applications.
---

# Plainroot Pointer Interaction

Use this skill for native Plainroot consumer input design and implementation. Coordinate with the other input skills and [Modeler design bible](https://github.com/LineageWorks/plainroot-docs/blob/main/plainroot-modeler-design-bible.md) for Modeler-specific decisions. Generalize only after consumer evidence.

## Shared input contract

Inspect the consumer's existing command, focus, event and configuration APIs and the installed Plainroot UI/Toolkit versions before proposing changes. Use existing public interfaces where supported; do not invent APIs. Route all input through the same named application commands, enabled-state checks, validation and undo transactions. Keep navigation and presentation state separate from document mutations. Never silently save, discard, approve or commit edits on input-mode changes. Use native Wayland delivery; do not bypass compositor ownership with raw device access. Preserve keyboard and accessible named controls for every primary action. Localize names, tooltips and announcements using the consumer localization skill. Record unsupported capabilities and test actual installed builds; synthetic tests do not establish physical-device acceptance.
## Pointer policy
- Use logical coordinates, correct surface-to-content transforms, scaling and clipping; for canvas hit testing use the same notation-aware scene geometry as rendering. Keep stable semantic IDs, distinguish view-local placement and shared edits, and preserve direction under RTL shell mirroring.
- Primary click selects or activates according to control semantics; secondary click opens context actions without silently changing unrelated state. Respect platform double-click interval, movement threshold and user button mapping. Hover is optional feedback, never the sole way to discover or activate actions. Do not require double-click for essential operations.
- Track press, motion, threshold, drag preview, release and cancellation explicitly. Use supported pointer capture only; handle focus loss, cancellation, resize, disappearing targets and release outside. Do not commit on hover or every motion event. Validate drop target and commit one undoable transaction for a completed edit; Escape restores baseline. Preserve normal text selection and scroll behavior.
- Modeler: selection, node movement, route bends, connection previews, exact position and click-only Move here; use valid endpoint feedback and cancellable connection tools. Multi-select, alignment and drag/drop require explicit scope and measured cost; do not claim unsupported operations. Remove from view differs from delete from model; show impact before destructive changes.
- Provide keyboard and single-click/non-drag alternatives for all drag actions, visible focus and selection distinct from hover, usable hit targets and context-menu keyboard equivalents. Test click versus drag, double click, wheel, fractional scale, zoom, overlapping objects, RTL, disabled controls, modal capture, high contrast, pointer cancellation and exact undo. Profile high-frequency motion and avoid unnecessary layout/repaint.
