# AGENTS.md

Context of kworkflows that the code and git do not say. The README (usage,
contract) and the header comment of each workflow are the source of truth
for what they cover. Update this file in the same PR as the change: replace
the outdated line, date it, cite the issue. History goes to NEWS.md.

## Goal

Replace the full workflows that each R package copies with
`kpkg.r::use_kpkg_github()` by reusable workflows called at a tag
(kbosirany/kpkg.r#10). GitHub equivalent of `kevin.orlando/kci.inrae`
(GitLab, forge INRAE).

Test of an addition: do several packages need it, and does it fit in a
workflow? Else it belongs to the package.

Quality attributes, in order (proposed on 2026-12-05, **to validate**): CI
reliability, simplicity for the packages, stability of the contract,
duration.

## Workflow

Issue, branch from `dev`, PR to `dev`; `dev` goes to `main` for a release,
then tag `vX.Y.Z` on `main`. Labels: GitHub defaults.

## Decisions in force

- 2026-12-11 (#23, kbosirany/kpkg.r#17, replaces #1 of 2026-12-05):
  too many repositories. The workflows moved to kpkg.r, called at its
  tag; kworkflows is archived. The decisions below now apply to the
  workflows of kpkg.r.
- 2026-12-05 (#1): no workflow-level permissions in the called workflows;
  the caller grants them (kpkg.r commit 29d945a).
- 2026-12-05 (#1): `r-image` as in kci.inrae: one image by branch
  (`main`, `dev`, a branch whose DESCRIPTION or Dockerfile differs from
  `dev`), cache in the registry. The workflow chooses the tag itself (on
  GitLab, the workflow of the project): nothing to set in the package.
- 2026-12-05 (#1): `r-pkgdown` runs the `dev/build_site.R` of the package,
  else `pkgdown::build_site()`; kpkg.r no longer provides a template of it.
  Contract with the script: `KPKG_DEST`, `PKGDOWN_DEV_MODE`.
- 2026-12-11 (#18, replaces #6 of 2026-12-05): `r-check` tests R release
  only by default (input `r` empty). R devel was dropped first: its job
  installed the dependencies in more than 7 minutes
  (kbosirany/kggplot#21); then oldrel-1: the packages of kpkg.r are used
  with a recent R. Trade-off accepted: no warning for the next or the
  previous version of R; a package can still add them.
- 2026-12-11 (#11, kbosirany/kquarto.r): the Dockerfile is the single
  source of the version of Quarto. The jobs on the runners install the one
  of its `ARG QUARTO_VERSION`; without it, no Quarto. Rejected: images for
  macOS and Windows (job containers need a Linux runner; no macOS image).

## Related repositories

- `kbosirany/kpkg.r`: writes the calling workflows (`use_kpkg_github()`).
- `kevin.orlando/kci.inrae` (forge INRAE): same contract on GitLab.
- `umr-g-eau/quarto.r` (forge INRAE): `build_site()` for the reports.
