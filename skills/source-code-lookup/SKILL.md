---
name: source-code-lookup
description: Find local source, existing APIs, installed libraries, and build/runtime artifacts before proposing dependencies; require an owner-approved rationale before adding external dependencies or language toolchains.
---

# Source Discovery and Dependency Admission

Use this skill when evaluating a library, API, protocol, build tool, language toolchain, or other external dependency. Establish what is already available and whether it fits before recommending duplication or addition. This is an investigation workflow; it does not authorize dependency changes.

## Read the project and machine guidance

- Read applicable `AGENTS.md`, project build instructions, architecture decisions, and the current task scope first. Treat roadmaps and design direction as planning unless they explicitly authorize implementation.
- Use the machine profile to determine source roots, installed-metadata tools, package-manager rules, build prefixes, and staging or installation conventions. Do not assume a distribution, package manager, filesystem layout, or installation prefix.
- Keep machine-specific paths and commands in the owning machine profile. Keep this shared skill limited to portable discovery and engineering rules.
- Keep discovery read-only. Do not install or upgrade host software, alter machine configuration, add a build or runtime dependency, vendor source into a project, or change a toolchain while investigating. When the task explicitly authorizes an isolated qualification build, fetch and stage candidates only in its specified prefix; that does not authorize adoption into a project or host.

## Search local sources first

Search in the configured local source roots and the relevant project workspace before relying on external recommendations.

1. Inspect the target project’s tracked source, build definitions, tests, dependency declarations, and current API boundaries.
2. Inspect sibling repositories, submodules, worktrees, and existing Plainroot APIs or already-approved dependencies that could provide the needed behavior.
3. Search the machine profile’s source caches, checked-out package books, archives, staged prefixes, and installed inventories where applicable.
4. Search interfaces as well as implementations: public headers, exported symbols, `pkg-config` module names, CMake or Meson targets, protocol definitions, linker inputs, feature flags, and runtime service contracts.

Use `rg` and `rg --files` with targeted paths. Exclude generated trees and caches unless they contain the artifact being qualified. For a Git result, record the repository root, revision, and relative path. Inspect a relevant submodule or worktree at its actual checked-out revision; do not infer its contents from the parent pin alone.

If local evidence leaves a material gap, consult authoritative upstream project documentation, source, security advisories, and relevant distribution recipes. Record direct source URLs and the version or revision checked. For archives, list member names first. Record the archive and matching member paths. If source inspection is needed, extract only the necessary members into a fresh temporary directory, reject absolute or `..` paths, and do not execute extracted scripts or binaries. A filename match alone does not establish that a usable API is present.

## Verify installed and usable libraries

Use the discovery tools permitted by the machine profile and distinguish these forms of evidence:

- executable found and its resolved path/version;
- source or headers found, with repository revision or archive provenance;
- build artifact or configured build found;
- development installation found, including headers and selected build metadata;
- runtime library or service found in the environment that will use it;
- API/ABI verified for the exact version and build options.

Where available, query `pkg-config` with `--exists`, `--modversion`, `--cflags`, and `--libs`, and inspect the selected `.pc` file. Check include paths, static and shared libraries, relevant environment overrides, and runtime resolution with suitable tools such as `readelf` or the profile’s linker-cache query. Package-manager metadata, a `.pc` file, a library filename, or a source checkout alone does not prove that the required API links and runs. If compatibility remains uncertain, use a small compile/link probe in a fresh temporary directory against the discovered installation; do not install anything to make the probe pass.

For staged SDKs, verify that the selected metadata, resolved headers and linked libraries stay inside the intended stage or its documented host dependencies. Record the metadata file and any prefix rewriting or sysroot.

Do not silently choose among multiple versions or prefixes. Record which one the project build and runtime actually select, plus any ABI or loader-path conflict.

## Compare existing solutions before proposing an addition

Check whether the exact required behavior is already covered by a Plainroot API, an approved dependency, a platform API, or a documented standard. For each plausible option, assess:

- API and ABI coverage for the requested behavior;
- compatibility with the project’s language, build system, target systems, and current dependency versions;
- direct and transitive build, test, and runtime dependencies;
- license and redistribution terms;
- upstream maintenance, release history, security response, and available provenance or integrity checks;
- binary size, runtime cost, portability, packaging, and long-term maintenance;
- whether a small adapter, optional integration, or internal implementation is sufficient.

Do not recommend a library solely because it is installed, appears in a package search, or is already used for an unrelated feature. Do not claim that an implementation is unusable because one search root was empty; state the exact search scope and remaining uncertainty.

Keep a verified, currently retained dependency available as a control for any proposed replacement. Compare the candidate against the same expected behavior and supported environments before proposing removal.

## Owner approval before admission

Before adding an external dependency or additional language toolchain, prepare a written justification and obtain explicit owner approval. This gate applies to required, optional, development, test, build, code-generation, and transitive dependencies, and to changes in project manifests, lockfiles, vendored trees, setup scripts, CI/build images, and host installation instructions.

The request should identify:

- the capability and project scope that require the dependency;
- why existing Plainroot, platform, and already-approved options do not meet the requirement;
- the exact upstream source, version or revision, license, provenance, and integrity evidence;
- the local source and installed-library evidence, plus any checks that could not be completed;
- direct and transitive dependencies, supported machines, ABI/build effects, and required language-toolchain changes;
- maintenance and security ownership, test and qualification plan, staging/install impact, and rollback or disable path;
- whether the dependency is required or can remain optional, and the alternatives considered.

Approval must name the dependency/toolchain and its intended scope. Approval for one machine, project, version, or qualification experiment does not authorize broader adoption. Presence on a machine, success of a local experiment, mention in a roadmap, or approval of a different dependency is not approval. Preserve existing dependencies during the investigation; removal or replacement requires separate authorization. If approval is absent, record the candidate as proposed or blocked and continue independent work.

After approval, follow the owning machine’s build and installation conventions. Use a fresh build directory and isolated prefix when the profile supports them, record exact source revisions and dependency versions, and keep qualification results separate from adoption approval.

When moving reviewed guidance into a shared workspace, confirm that each alias resolves to the reviewed skill at the approved revision. Keep existing alias targets and permissions in the comparison. If rollback is needed, restore the prior alias and revision through the owning workspace workflow.

## Report the evidence

Return a concise report with:

1. the capability and scope investigated;
2. machine-specific search roots and tools used;
3. source, build, development-installation, runtime, and API evidence;
4. viable options and compatibility, license, maintenance, and dependency tradeoffs;
5. the recommendation and its limits;
6. any requested owner decision, stated explicitly.
