# Design

## Context

See `proposal.md` - Why. The repository is a Python package (`scraper-parser`) with source under `src/`, tests alongside modules, and an OpenSpec root at `openspec/`. The project has no committed specs under `openspec/specs/`, and the marker must not affect packaging or runtime.

## Goals / Non-Goals

**Goals:**

- Provide a visible, minimal artifact for verifying the OpenSpec workflow end to end.
- Keep the change isolated to a single root-level documentation file.

**Non-Goals:**

- Modifying Python source, tests, dependencies, or package metadata.
- Establishing a permanent documentation convention.

## Decisions

- **Place `TEST_OPENSPEC.md` at the repository root.** It is easy to find, does not belong to any Python package, and is not included by the packaging configuration. Keeping it out of `src/` avoids accidental packaging and import side effects.
- **Content is a short Markdown note containing "hello world".** Plain Markdown requires no tooling; the file is temporary and safe to delete. Considered embedding test scaffolding or verifying file presence with an automated check; rejected as unnecessary for a throwaway marker.
- **Add no automated test for the file.** A test would outlive the temporary marker and add maintenance cost; the file's presence is verified manually as part of the workflow check.

## Risks / Trade-offs

- [The marker could be mistaken for permanent documentation] → The proposal marks the file as temporary; `tasks.md` schedules its removal after the workflow check.
- [The marker could be forgotten in the repository] → Removal of the temporary marker after the workflow check is listed as workflow follow-up in `tasks.md`.
