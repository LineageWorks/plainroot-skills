---
name: plainroot-gestures
description: Design, implement and verify touchpad and touchscreen gestures in Plainroot applications, including workspace and document navigation.
---

# Plainroot Gestures

Use this skill for native Plainroot consumer input design and implementation. Coordinate with the other input skills and [Modeler design bible](https://github.com/LineageWorks/plainroot-docs/blob/main/plainroot-modeler-design-bible.md) for Modeler-specific decisions. Generalize only after consumer evidence.

## Shared input contract

Inspect the consumer's existing command, focus, event and configuration APIs and the installed Plainroot UI/Toolkit versions before proposing changes. Use existing public interfaces where supported; do not invent APIs. Route all input through the same named application commands, enabled-state checks, validation and undo transactions. Keep navigation and presentation state separate from document mutations. Never silently save, discard, approve or commit edits on input-mode changes. Use native Wayland delivery; do not bypass compositor ownership with raw device access. Preserve keyboard and accessible named controls for every primary action. Localize names, tooltips and announcements using the consumer localization skill. Record unsupported capabilities and test actual installed builds; synthetic tests do not establish physical-device acceptance.
## Gesture policy
- Distinguish indirect touchpad gestures from direct touchscreen contacts; inspect Toolkit and compositor protocol support, including Wayland pointer gestures and touch events. Treat missing delivery as a capability limitation; never assume hardware or compositor support.
- For modeling and similar canvas consumers, propose two-finger pan and pinch zoom; three-finger horizontal swipe switches workspace configurations, vertical swipe switches open documents. Apply only where these concepts exist. Do not override ordinary scrolling in lists or text controls.
- Modeler approved order: Workbench, Focus, Adaptive. Horizontal previous/next changes workspace, vertical previous/next changes document. Proposed default left/up next, right/down previous, non-wrapping; verify RTL logical horizontal direction and user preferences. Preserve each document's history, dirty state, selection, camera, drafts and proposals. Keep active workspace on document switch unless configured otherwise.
- Use begin/update/end/cancel lifecycle, finger count, dominant-axis lock, configurable threshold and one committed navigation per gesture. Cancel on compositor cancellation, focus loss, invalid target or insufficient movement. Do not mutate model during preview. Respect reduced motion; provide a nonanimated transition and optional transient position indicator. Do not consume gestures owned by another control or compositor.
- Provide discoverable button and keyboard equivalents; support disable/remap where feasible. Avoid gesture-only actions. Test one document, endpoints, diagonal motion, interrupted gestures, finger count changes, resize, RTL, multiple devices and compositor conflicts. Touchpad testing does not establish touchscreen acceptance.
