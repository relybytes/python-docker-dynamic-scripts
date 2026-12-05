# CI

`.github/workflows/main.yml` builds the Docker image on pushes to `main`, on
tags and on pull requests to `main`. It pushes the image to GHCR only for a
push to `main` or a tag.

## Public repository safeguards

This repository is public, so anyone can open a pull request from a fork. The
workflows and settings keep that code away from the repository's token, cache
and packages:

- **Fork pull requests are skipped.** Every job that runs on `pull_request`
  carries
  `if: github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository`:
  a pull request from a branch of this repository runs, one from a fork does
  not. To test a contributor's change, a maintainer pushes it to a branch here.
- **Approval for outside collaborators.** The repository asks for a
  maintainer's approval before running any workflow of an outside collaborator
  (`all_external_contributors`), not only first-time ones.
- **Read-only token by default.** Each workflow sets `permissions:
  contents: read` at the top; a job asks for more only where it needs it.
- **Rulesets.** `main` cannot be deleted or force-pushed. Release tags
  `v*.*.*` cannot be moved or deleted once pushed; the shorter alias tags
  (`v1`, `v1.2`) stay movable.
- **GitHub-hosted runners only.** The organization's self-hosted runner groups
  do not accept public repositories, and these jobs must not move there: a
  self-hosted runner keeps state between jobs and sees the internal network.
