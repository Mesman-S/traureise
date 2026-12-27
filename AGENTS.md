# AGENTS.md

Fork-specific guidance for OpenCode. General project guidance in `CLAUDE.md` also applies except where
that file labels it upstream-only or this file defines fork-specific behavior. `opencode.jsonc` loads
both files explicitly. These rules apply to new work; existing commits and merges are grandfathered.

## Fork branching

- `main` tracks the upstream baseline. It is not the active development branch or current release
  branch for this fork.
- `integration` represents the current code state of this fork. Fetch and branch from the latest
  `origin/integration`.
- Use `topic/<name>` for features and fixes that may be contributed upstream.
- Use `fork/<name>` for fork-specific customizations.
- For contributions to the original Traureise repository, follow the upstream workflow in `CLAUDE.md`
  instead.

## Commits and ADRs

- Fork commits do not require issue numbers or the upstream `TRAUREISE #<n>:` prefix. Use clear commit
  subjects.
- Document significant fork architectural decisions as MADR files in `docs/adr/fork/`, numbered
  independently from upstream ADRs.

## Merging

- Agents may merge small, low-risk changes directly into `integration`.
- Bigger changes require a pull request targeting `integration`. When unsure whether a change is small,
  treat it as bigger.
- Always ask for and receive the user's explicit OK immediately before merging, whether directly or
  through a pull request.
- The current CI workflows run on pull requests and pushes to `main`, but not on direct pushes to
  `integration`.

## Provisional release strategy

- Prototype fork development on `integration`; it represents the fork's current code state.
- No fork version tagging, promotion, or deployment procedure has been chosen yet.
- Do not create fork release tags or deploy from `main` assuming it contains the fork's current changes.
- Define and document the release procedure before the first formal fork release.
