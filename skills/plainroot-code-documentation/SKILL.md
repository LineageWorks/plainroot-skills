---
name: plainroot-code-documentation
description: Write, review, and generate source-level API documentation for Plainroot projects. Use for public C and C++ contracts, maintainer source references, or the PlainrootDE Doxygen HTML and XML builds.
---

# Plainroot code documentation

## Write the contract in its owning project

Inspect the declaration, implementation, and relevant tests or examples. For a
library, check the owning project's build and install declarations to identify
the interface consumers can use. Check versioned declarations individually
when behavior differs. Keep implementation notes near the code they explain.

- Add `@file` and a short `@brief` to an interface header. Give readers a
  starting point for using the interface and identify any build-dependent or
  experimental API they can encounter there.
- Put Doxygen comments immediately above the relevant declaration. Use `/**<`
  after a field or enum value when the description belongs to that member.
  Convert accurate existing comments where their attachment is clear. Use
  backticks for literals such as `@media` and `<locale>/LC_MESSAGES` so the
  generator treats them as text.
- Explain what the caller needs to know. Cover initialization and version
  fields, ownership and borrowed lifetimes, size and offset units, nullable
  inputs, output state on failure, callback execution context, and required
  synchronization where applicable. Use `@param[in]`, `@param[out]`, `@return`,
  and `@retval` when they clarify the contract. Link lifecycle pairs with `@see`.
- Keep IPC, CLI, and Lua contracts in their owning formats. The umbrella's
  `docs/api/runtime.md` locates these guides, including the desktop LuaLS stubs.
  Update that index when an entry point or guide location changes.

## Generate and verify the reference

Use the PlainrootDE umbrella checkout with its first-party submodules
initialized. Follow `DEVELOPMENT.md` under **Generate the API reference** for
dependencies. `docs/api/build.py` discovers tracked inputs and applies
`docs/api/Doxyfile`. The public build uses first-party native headers under
`include/`. The maintainer edition also browses native implementation files,
detail headers, examples, and tests. An added header must be tracked before
the generator can discover it.

```sh
just docs
just docs --internal
```

Run `just docs` for public interface changes. Use `just docs --internal` for
implementation documentation or when the request covers both editions.
Each writes `html/index.html` and `xml/index.xml` under `build-docs/api/` or
`build-docs/internal/`, respectively. Use a checkout at the intended pinned
revision when generating release documentation.

Check Doxygen diagnostics and open the generated page for a changed symbol.
Confirm its prose attaches to the intended declaration and its header link
resolves to the expected include path. For changes to source discovery or
preprocessing, check the HTML component catalog and XML index for every
affected input and export. When changing comments only, check the diff for
changes to code tokens. A symbol can appear in the index with only its
signature. Report prose coverage and index coverage accurately.

When the user requests a different destination, deliver each requested edition
as a complete directory so its relative links, search assets, and XML compound
files travel together. Verify the output in that destination. Generated files
under `build-docs/` are ignored by Git.

## Chapter 08 documentation acceptance

Follow the [approved roadmap](https://github.com/LineageWorks/plainroot-docs/blob/989cf18b0bac7b684a30b160df57f79bb572ae75/plainroot-second-design-iteration.md). Distinguish design proposals, approved directions, installed contracts and scoped qualification evidence. Record dependency changes, source/stage revisions, actual tests and limitations, recovery and handover proportionately. Reuse the existing generator; do not publish speculative API signatures. Keep authored manuals/tutorials separate from generated references; English canonical developer/maintainer references initially, progressive user localization with source revision and exact identifiers. Exclude private information and credentials.

For future plainroot-vt, both Terminal amendments govern: headless in-house C/C++ Meson emulation, protocol-neutral graphics, independent compatibility adapters, no mandatory Ghostty/Zig/Kitty/external engine in target. Document actual interfaces only after inventory and implementation; distinguish current backend from target and preserve migration qualification requirements.
