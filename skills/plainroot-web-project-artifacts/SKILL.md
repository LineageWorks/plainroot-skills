---
name: plainroot-web-project-artifacts
description: Create and maintain the required Plainroot Modeler model and Plainroot Designer file for each project in the plainroot-web workspace. Add the project-owned Plainroot IDE profile once supported. Use when starting a web project, changing its architecture or interaction flow, or reviewing a milestone.
---

# Plainroot Web project artifacts

Develop Plainroot Web alongside Modeler, Designer, and IDE. Keep the editable
artifacts with each project and review them alongside the work they describe.
An umbrella diagram may show how projects fit together. Each project still
needs its own artifacts for its responsibilities and workflows.

## Required for each project

- **Modeler model.** Create or update a `*.model.json` file in the supported C4
  format. Show the project's actors or consumers, responsibilities, boundaries,
  and relevant runtime dependencies and data flows. Use the Modeler repository's
  `fixtures/notes.model.json` as a format reference. Use shared element IDs
  across context and container views when both views describe the same system.
- **Designer file.** Save an editable Plainroot Designer JSON document for the
  project's primary interaction. For a headless service, design a real
  consumer or operator workflow that exercises the service and label who owns
  that UI. For the supported formats and export options, see the Designer
  README and its `tests/settings.json` and `tests/application.json` examples.
  Keep generated code or screenshots alongside the editable source where
  needed. A checked-in design can guide a hand-written React view.
- **IDE project profile, once supported.** When Plainroot IDE supports saving
  and reopening a portable project profile for the project's workflow, create
  the profile using the IDE's supported format. Store repository-relative
  paths and the applicable build, test, and run settings. Keep credentials,
  account profiles, and machine-local paths out of the file. Until the IDE
  supports the workflow, record it as pending in the project's documentation
  and use its existing commands.

Follow the project's existing artifact layout. If none exists, keep models and
designs under `design/` in the owning project. Put the IDE profile where the
IDE expects it. Link the artifacts from the project README or design index.
Update the model when boundaries change and update the Designer file when
the interaction changes.

## Review in parallel

Open the artifacts in the pinned tools or run their supported import,
validation, or export commands. Verify supported IDE profiles from the project
checkout. Record missing tool capabilities and unverified artifacts in the
project's milestone notes. Use concrete gaps from the web work to guide
Modeler, Designer, and IDE development in their owning projects.
