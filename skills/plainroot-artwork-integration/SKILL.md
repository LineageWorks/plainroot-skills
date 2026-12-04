---
name: plainroot-artwork-integration
description: Use when selecting, creating, licensing, packaging, or integrating artwork for PlainrootOS or PlainrootDE projects; consult plainroot-art for canonical assets and installation guidance.
---

# Plainroot Artwork Integration

Use [`plainroot-art`](https://github.com/LineageWorks/plainroot-art) as the shared source for Plainroot artwork, icon themes, wallpapers, branding, and asset metadata. It is an asset project, not a linkable runtime library.

## Find and select assets

- When a local checkout is available, read its `README.md`, `ASSET-MANIFEST.json`, and the README or release notes in the specific collection before selecting assets. If it is not checked out, use the canonical repository and its pinned revision rather than making an untracked duplicate in a consumer project.
- Use assets marked approved or released for user-facing work. Treat drafts, development collections, and candidates pending review as opt-in; do not install or present them as approved unless the user requests that collection.
- Preserve master SVG sources and approved release bytes. Add a new variant or release instead of silently replacing an existing approved asset.

## Create or update artwork

- Put canonical artwork in the appropriate collection in `plainroot-art`; keep consumer projects focused on product behavior and integration.
- When adding an imported collection or release, record its source, destination, status, and integrity metadata in `ASSET-MANIFEST.json`. Keep collection-specific attribution and notices alongside the assets.
- Use the image-generation skill for new raster artwork when appropriate. For vector or icon work, follow the source format and conventions of the existing collection.

## Apply the license correctly

- The repository license is CC BY-SA 4.0 for material Lineage Works has the right to license. Preserve any asset-specific notices and do not apply this license to third-party material without rights to do so.
- When redistributing licensed artwork, give appropriate attribution, link to the license, and indicate modifications. Share adapted material under CC BY-SA 4.0 or a compatible license as its terms require.
- CC BY-SA 4.0 does not grant trademark rights. Do not imply trademark clearance, endorsement, or rights beyond the licensed copyright material.

## Integrate assets into applications

- Check `plainroot-art/meson.build` and `meson_options.txt` for current install paths and opt-in collections. Install the data through the owning project's package or staged prefix; do not depend on a developer's absolute checkout path or invent a `dependency('plainroot-art')` link step.
- The current default data destinations are `$datadir/icons/` for icon themes, `$datadir/backgrounds/plainroot/` for wallpapers, and `$datadir/plainroot-art/` for branding and asset metadata. Optional game, plugin, source-artwork, development, and streaming collections are controlled by Meson options; check the current defaults before enabling them.
- At runtime, resolve installed data through the application's configured data paths and handle optional assets being absent. Verify the package includes the collection and Meson option the application expects.
