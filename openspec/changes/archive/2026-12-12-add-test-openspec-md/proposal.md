# Proposal

## Why

We want a lightweight, verifiable signal that the OpenSpec change workflow is functioning end to end, without touching any package code. A temporary marker file at the repository root provides that signal and can be removed after validation.

## What Changes

- Add a temporary `TEST_OPENSPEC.md` file at the repository root.
- The file contains a simple "hello world" note.
- The file is not part of the shipped package; no breaking changes.

## Capabilities

### New Capabilities

- `test-openspec-marker`: a temporary repo-root marker file `TEST_OPENSPEC.md` containing a "hello world" note, independent of package code.

### Modified Capabilities

<!-- None. No existing capability requirements change. -->

## Impact

- One new file at repository root: `TEST_OPENSPEC.md`.
- No changes to `src/`, no API changes, no dependency changes.
- Not packaged (project uses a `src/` layout; only `src/` packages are distributed) and not ignored by `.gitignore`.
