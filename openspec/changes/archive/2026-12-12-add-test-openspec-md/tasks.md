# Tasks

## 1. Create the temporary marker

- [x] 1.1 Add `TEST_OPENSPEC.md` at the repository root containing a short "hello world" note; verify the file exists at root and its content includes "hello world".
- [x] 1.2 Confirm the marker stays outside the package: verify no file under `src/` references `TEST_OPENSPEC.md`, and that `pyproject.toml` and `MANIFEST.in` need no changes.

## 2. Verify the repository is unaffected

- [x] 2.1 Run the existing test suite (`python -m pytest`) with the marker present and verify it passes.
- [x] 2.2 Temporarily rename `TEST_OPENSPEC.md`, run `python -m pytest`, verify it still passes, then restore `TEST_OPENSPEC.md` containing a "hello world" note.

## Workflow follow-up

- Remove `TEST_OPENSPEC.md` after the workflow check is complete; verify `git status` no longer lists it.
- Archive the change after the project's review requirements are satisfied; verify the archived change appears under `openspec/changes/archive/`.
