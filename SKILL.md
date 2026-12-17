---
name: moonbit-spec-test-development
description: Create formal spec-driven MoonBit APIs and test suites. Use when asked to set up a spec.mbt, spec-driven tests, or a formal contract-first workflow (e.g., "set up a formal spec & test suite for Yaml in MoonBit"), including moon.mod/moon.pkg scaffolding and guidance to implement in separate files.
---

# MoonBit Spec & Test Development

## Overview
Define a formal API contract in `<pkg>_spec.mbt`, write type-checked tests against it, and scaffold a minimal MoonBit module so `moon check` passes before implementation work begins.

## Workflow

###  Confirm API surface (if needed)
- Infer the package name from context; only ask if ambiguous.
- Confirm the API surface: core types, entry points, error types, and any versioning needs.

###  Scaffold the module using `moon new` (preferred for new projects)
- Use `moon new yaml` for the example below, or create `moon.mod` and `moon.pkg` from the templates. Migrate legacy JSON manifests with `moon fmt`.

###  Write the formal spec (`<pkg>_spec.mbt`)
- Use bodyless `declare pub type` and `declare pub fn` for opaque types and functions implemented later.
- Define concrete error variants once. Put `#derive(Debug, Eq)` before the type declaration when tests need these traits.
- Keep the spec as the contract: treat it as read-only after creation; implementation goes in new files under the same package.
- Use `pub(all)` for types you need to construct in tests; keep `pub` for opaque types.


###  Write spec-driven tests
- Create `<pkg>_easy_test.mbt`, `<pkg>_mid_test.mbt`, and `<pkg>_difficult_test.mbt` (or similar) in the same package.
- In black-box tests, qualify package symbols with the package alias (`@yaml` below). Use `assert_eq` for values or `json_inspect` for JSON snapshots.
- Call raising functions directly in success tests. For expected errors, match the error in `catch` and fail on success in `noraise`.
- Try to make the tests rich enough to validate the spec surface.

###  Validate
- Run `moon check` first. On MoonBit 1.0 RC2, unresolved declarations emit `E0068`. Tests can type-check against them, but executing a stub fails.
- Implement the declarations in a separate file. Run `moon check --deny-warn` and `moon test` once all declarations are implemented.

## Templates
- See `references/templates.md` for scaffolding and file templates.
