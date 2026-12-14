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


## Second Design Iteration — approved input direction

See [Chapter 07](https://github.com/LineageWorks/plainroot-docs/blob/94072267128495db672b4da9c659fa0c0ded4e6d/plainroot-second-design-iteration.md). Design approval is not API availability or implementation authorization. Preserve existing runtime mappings until inventory, explicit migration approval and qualification; standard native compatibility remains mandatory, independent compositor production deferred.
- Context, compositor reservations and active ownership determine gesture scope, not contact count alone. Preserve Modeler three-finger horizontal workspace/vertical document requirements; four-contact desktop navigation is research, not mandatory hardware or assigned default. Keyboard-free semantic scopes need not emulate Super/Ctrl.
- Existing Toolkit pointer gesture discovery and per-window swipe/pinch lifecycle callbacks are documented; inspect installed headers and native capabilities. Physical DS4 two-contact scrolling verified; virtual pinch/swipe/cancel fixtures qualified within recorded scope. Physical pinch/cancellation/three-contact acceptance and direct touchscreen qualification remain outstanding. DS4 two contact slots cannot satisfy three-contact gate. Snake physical DS4 button/axis evidence is separate from gesture or desktop qualification.
- Distinguish recognition/completion thresholds and stable axis locking. Support qualified translation/scale/rotation dimensions; avoid duplicate scroll/gesture execution. Explicit contact changes, modal/output/device loss, stale target and mapping reload cancellation; no silent owner transfer. Direct touch tap/long press/drag and edge gesture policies need independent qualification.
- Device-aware profiles may preserve mappings/calibration across reconnect with explicit ambiguous identity handling. Controller directional/analog actions and game-owned input remain distinct; no universal desktop button reservation or raw-input bypass. Billiards Manager is not a game or controller qualification driver.
- Apply quantized resizing research to compatible touch geometry, not continuous content zoom. Keep transition previews separate from committed navigation; reduced motion/static alternatives and bounded processing, preserve handwriting/drawing trajectories. No fixed thresholds, new dependencies or implementation authorization implied.
