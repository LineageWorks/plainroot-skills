# Plainroot Skills

Versioned Codex skills shared across PlainrootDE and independent Plainroot
projects.

| Skill | Use it for |
| --- | --- |
| [Plainroot Agent Memory](skills/plainroot-agent-memory/SKILL.md) | Recall and maintain project-scoped context through the optional memory client. |
| [Code documentation](skills/plainroot-code-documentation/SKILL.md) | Document source-level API contracts and verify the generated HTML and XML references. |
| [Consumer localization](skills/plainroot-consumer-localization/SKILL.md) | Maintain English source strings and German, Russian, Arabic, and Hebrew catalogs. |
| [Material Design 3](skills/material-design-3/SKILL.md) | Design and review PlainrootUI components and consumer interfaces. |
| [Artwork integration](skills/plainroot-artwork-integration/SKILL.md) | Find, license, package, and integrate assets from plainroot-art. |
| [Web project artifacts](skills/plainroot-web-project-artifacts/SKILL.md) | Keep a Modeler model, a Designer file, and a supported IDE profile with each Plainroot Web project. |
| [Script usage](skills/plainroot-script-usage/SKILL.md) | Run focused Meson tests and localized commands in the right environment. |
| [Script integration](skills/plainroot-script-integration/SKILL.md) | Reuse shared commands and Bash helpers from project workflows. |
| [Plainroot Gestures](skills/plainroot-gestures/SKILL.md) | Design, implement and verify touchpad and touchscreen gestures in Plainroot applications, including workspace and document navigation. |
| [Plainroot Keybindings](skills/plainroot-keybindings/SKILL.md) | Design, implement and verify configurable keyboard shortcuts, logical modifiers, command routing and focus navigation for Plainroot applications. |
| [Plainroot Pointer Interaction](skills/plainroot-pointer-interaction/SKILL.md) | Design, implement and verify mouse clicks, pointer movement, hover, selection, drag and contextual actions in Plainroot applications. |
| [Plainroot Freedesktop](skills/plainroot-freedesktop/SKILL.md) | Implement and verify Freedesktop interoperability, XDG directories, desktop registration, MIME, icons, portals and services. |

## Use from a development workspace

The Plainroot development workspace pins one checkout as the
`plainroot-skills` submodule. From the workspace root, initialize the pinned
revision with `git submodule update --init plainroot-skills`. Workspace
`.agents/skills/` entries link to the canonical skill directories here.

For a standalone checkout, clone this repository as a sibling before
starting Codex. For automation, set `PLAINROOT_SKILLS_REV` to a reviewed commit.

```sh
git clone https://github.com/LineageWorks/plainroot-skills.git
git -C plainroot-skills checkout --detach "$PLAINROOT_SKILLS_REV"
```

To expose a skill to another project, link its directory under that project's
`.agents/skills/`. For example, run these commands from the sibling project.

```sh
mkdir -p .agents/skills
ln -s ../../../plainroot-skills/skills/material-design-3 .agents/skills/material-design-3
```

Keep project-specific skills in the repository that owns their workflow.
Update each shared skill and its metadata here, then advance the workspace
pin to the reviewed commit.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
