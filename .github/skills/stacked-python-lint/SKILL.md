---
name: stacked-python-lint
description: Migrate a legacy Earthwave Python repository to the current python-template tooling and uv, including ty, using one reviewable stacked branch per tool.
---

# Modernize Python tooling with stacked branches

Use this workflow when asked to bring a legacy Earthwave Python repository in
line with `earthwave/python-template`. Adapt it to the target repository; do not
copy this skill's examples, versions, exclusions, or contracts blindly.

## 1. Inspect and plan

1. Check the working tree, current branch, remotes, existing branches, project
   instructions, Python versions, packaging, lockfiles, tests, and CI/release
   workflows. Do not overwrite or commit unrelated changes.
2. Compare the **current** default branch of `earthwave/python-template` with
   the target's `pyproject.toml`, Renovate configuration, Ruff configuration,
   workflows and `.pre-commit-config.yaml`. Also inspect the shared Ruff workflow
   and Renovate uv preset used by the template. Record the template revision
   and relevant differences. Use the versions and rules current at the time,
   not versions from an old migration.
3. Inventory the template's tools, including uv, Ruff, Pydoclint, ty, Arid,
   Import Linter, Deptry, Vulture and prek. Check for additional tools in the
   current template. Identify existing configuration that already satisfies
   each requirement, and preserve useful repository-specific behavior.
4. Determine whether Dockerfiles and CI images are actually used by builds,
   deployment, runtime or external consumers. Propose a standard uv image if
   appropriate, but do not delete or replace a runtime image without confirming
   the consequences and obtaining the user's approval.
5. Present a plan when requested, including the base branch, branch order,
   anticipated behavior changes, ty findings strategy, validation, and any
   important decisions. Ask before making consequential scope or behavior
   changes.

## 2. Build the stack

Start from the agreed, up-to-date base. Implement one tool at a time: branch
from the previous completed branch, make only that tool's changes, validate
them, and commit before creating the next branch. The following is an example;
adjust for the actual template and dependency order:

| Branch | Base | Purpose |
| --- | --- | --- |
| `lint-uv` | default branch | Packaging, lockfile, development and CI migration |
| `lint-ruff` | `lint-uv` | Template Ruff rules and local Pydoclint |
| `lint-ty` | `lint-ruff` | Type checking and fixes |
| `lint-arid` | `lint-ty` | Duplicate-code checks |
| `lint-import-linter` | `lint-arid` | Architecture contracts |
| `lint-deptry` | `lint-import-linter` | Dependency checks |
| `lint-vulture` | `lint-deptry` | Dead-code checks |
| `lint-prek` | `lint-vulture` | Local hooks for enabled tools |

If a branch already exists, inspect it and agree on how to proceed; never
overwrite it or force-push without explicit approval. Each branch should
build and pass its own enabled checks; do not depend on fixes introduced by a
later branch. When resolving a finding requires a behavioral change, test it
and discuss any change to the public API or user-facing behavior.

### Comments

- Leave existing comments unchanged: same text, wrapping, punctuation, and position.
- Do not rephrase, reformat, move, add, or delete comments except when required as part of linting or style cleanup for tools to pass.
- Change a comment only when the same edit changes the code or workflow behavior that comment describes, and the old text would then be factually wrong. Update only that comment, and only as much as needed to make it accurate again.

### uv and workflows

- Preserve the package name, import paths, Python support, entry points,
  included files, dependency semantics, versioning and release behavior.
  Keep published dependency requirements distinct from the lockfile's tested
  resolution. Add direct runtime dependencies for modules the project imports.
- Migrate development, testing, building and publishing commands to uv.
  Commit the lockfile and verify it is current. Preserve private index
  authentication and never copy credentials into source, logs or images.
  Validate a source and wheel build, package contents, and version selection;
  do not publish or create tags merely to test a release workflow.
- Add the template's root `renovate.json` extending the shared Earthwave uv
  preset, adapting existing configuration rather than overwriting it. Check
  for overlapping Dependabot or other update jobs and ask the user before
  disabling them. Verify the Renovate app and private-registry access are
  configured, and report any unverified setup; never add credentials to files.
  Check whether legacy exact uv constraint dependencies block automated
  upgrades; discuss removing redundant pins while retaining the tested lockfile
  and any intentional package requirements.
- Structure changed workflows like the current template, while retaining
  necessary project-specific secrets, runners, GPU needs and release steps.
  A distroless uv image has no shell: use a verified shell-capable image for
  shell-based steps. Check that the selected image, Python and native-library
  setup work together.

### Ruff and Pydoclint

- Keep or adopt the shared Ruff workflow, compare all current template rules,
  and fix findings without weakening existing behavior. Preserve justified
  project-specific exceptions only when necessary and document the reason.
- Install Pydoclint as a development dependency. Its CI check belongs behind
  the shared Ruff workflow, not a duplicate job. Verify the shared workflow's
  actual options, including short-docstring behavior, and use matching options
  locally. If stricter template settings uncover a substantial legacy backlog,
  discuss the scope before changing enforcement.

### ty

- Include ty in the stack: install and configure it for the actual package and
  test paths, run `uv run --locked ty check`, and add it to the lint workflow.
  Add its prek hook when introducing or updating prek. Preserve any necessary
  runtime annotations.
- Investigate reported issues; fix real defects and improve type information
  without adding unsafe casts, broad ignores, or changing runtime behavior to
  appease the checker. Add targeted tests for fixes that affect behavior.
- If existing findings make a clean check impractical, report the count and
  categories and ask the user how to proceed. Do not silently drop ty, disable
  the CI check, or introduce a baseline or broad suppression without explicit
  approval. If the user approves an incremental baseline, document its exact
  scope and verify that new findings still fail.
- where possible sanitise the use of `str` and `Path` arguments. Prefer working with `Path` arguments but allow `Path | str` at the method signatures where this simplifies updates.
- avoid using `Any` where possible. Favour more precise typehints when available, but it is OK to use `Any` when the flexibility is required. For example, it is OK to use `Any` for dictionary fields.
- prefer suppression of violations over casting values to new datastructures.
- prefer suppression of violations over AssertionError checks.
### Arid, Import Linter, Deptry and Vulture

- Apply the current template's Arid settings and refactor real duplication
  while preserving behavior and test coverage; avoid mechanical refactors that
  conceal duplication or alter semantics.
- Define Import Linter contracts from the target's actual architecture.
  For example, forbid foundational helpers from depending on orchestration
  only if that boundary is valid. Run `uv run --locked lint-imports`.
- Run `uv run --locked deptry .`; declare genuinely imported runtime
  dependencies directly. Investigate apparently unused dynamic plugins and
  optional backends before removing them. Document narrowly scoped exceptions
  where an indirect runtime dependency is actually required.
- Run Vulture at the template's confidence level on appropriate source and
  test paths. Investigate dynamic APIs, decorators and pytest fixtures before
  removal; document narrowly scoped exceptions for real false positives.

### prek

Follow the template's hook structure, adapted to the repository. Include
Ruff, Pydoclint, ty, Arid, Import Linter, Deptry and Vulture when enabled.
Whole-project checks must not accidentally be restricted to staged filenames;
Ruff may format/fix staged files, which the developer must review and restage.
Keep local Pydoclint consistent with shared CI. Offer a manual pytest hook and,
if appropriate, an opt-in test-on-commit hook. Document installation and
running hooks. Do not install Git hooks automatically without user approval.

## 3. Verify and hand off

- For each branch, run the new check, affected tests, earlier enabled checks,
  and lockfile validation. On the final branch, run the complete test suite,
  all enabled lint checks, hook configuration validation and hooks, plus a
  package build. Validate Renovate configuration and parse modified workflow
  YAML; verify command/image assumptions. A local check is not a substitute for
  an actual CI or dependency-bot run.
- Check clean status, branch ancestry and one coherent commit per tool. If the
  user requests pushing, push without force and verify the remote branch tips
  and upstreams. Create PRs only when requested.
- For stacked PRs, use each preceding branch as the next PR's base. For
  example, compare `main...lint-uv`, then `lint-uv...lint-ruff`, then
  `lint-ruff...lint-ty`. Give the user the ordered branches or compare links.
  Report skipped or blocked work, approved exceptions, test results, and
  whether remote CI and publishing were actually exercised.
