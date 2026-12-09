# Plainroot Skills

These instructions apply to the public shared-skills repository used by
PlainrootDE and independent Plainroot projects.

## Skill ownership

- Keep reusable, project-neutral guidance under `skills/<skill-name>/`.
- Keep project-specific workflows in the repository that owns them. Plainroot
  Web drafts currently live in the `plainroot-web-skill/` directory in the
  Plainroot Web workspace; they are not shared skills until reviewed and merged
  here.
- Before adding a skill, check for overlap with existing skills and state its
  trigger, intended users, prerequisites, and workflow clearly.
- When adding or changing a skill, keep this repository's README catalog and
  any skill metadata in sync.

## Repository conventions

Keep skills self-contained and link to supporting resources by repository
relative paths. Do not include credentials or machine-local configuration.
Preserve the repository's GPL-3.0-or-later license for contributed material.

This repository is pinned by consumer workspaces. Commit and review skill
changes here first; advance each workspace pin only after the new commit is
available and the consumer is ready to use it.
