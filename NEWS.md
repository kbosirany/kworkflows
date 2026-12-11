# kworkflows (archived)

- The workflows moved to kpkg.r 0.3.0, unchanged from kworkflows
  1.3.0: `uses: kbosirany/kpkg.r/.github/workflows/<wf>.yaml@<tag>`
  (kbosirany/kpkg.r#17). This repository is archived; its tags stay
  (#23).

# kworkflows 1.3.0

- `r-check` tests R release only by default: the input `r` defaults to
  `'[]'`, no more R oldrel-1. Add it back with `r: '["oldrel-1"]'` (#18).

# kworkflows 1.2.0

- `r-check` and `r-coverage`: the jobs on the runners install the Quarto
  CLI when the Dockerfile of the package declares
  `ARG QUARTO_VERSION=<version>`, at this version; new input `dockerfile`
  (#11).
- `r-check` and `r-coverage` set `NOT_CRAN=true` in the image too: there,
  `testthat::skip_on_cran()` skipped the tests, as setup-r, which sets it
  on the runners, does not run (#13).

# kworkflows 1.1.0

- `r-check` no longer tests R devel by default: the input `r` defaults to
  `'["oldrel-1"]'`. Add it back with `r: '["devel", "oldrel-1"]'` (#6).

# kworkflows 1.0.0

- Reusable workflows `r-check`, `r-coverage` and `r-pkgdown`, from the
  templates of kpkg.r 0.2.0 (#1). `r-pkgdown` runs `dev/build_site.R` when
  the package has it, else `pkgdown::build_site()`, and sets `KPKG_DEST`.
- `r-image`: image of the package, built from its Dockerfile and pushed to
  ghcr.io, as the component `r-image` of kci.inrae (#1). The other
  workflows take it with the input `image`.
- `r-check`: inputs `os` (systems with R release) and `r` (other versions
  of R on Ubuntu), as JSON arrays; the defaults give the 5 jobs of
  r-lib/actions (#1).
