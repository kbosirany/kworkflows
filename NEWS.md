# kworkflows (development version)

- Reusable workflows `r-check`, `r-coverage` and `r-pkgdown`, from the
  templates of kpkg.r 0.2.0 (#1). `r-pkgdown` runs `dev/build_site.R` when
  the package has it, else `pkgdown::build_site()`, and sets `KPKG_DEST`.
- `r-image`: image of the package, built from its Dockerfile and pushed to
  ghcr.io, as the component `r-image` of kci.inrae (#1). The other
  workflows take it with the input `image`.
- `r-check`: inputs `os` (systems with R release) and `r` (other versions
  of R on Ubuntu), as JSON arrays; the defaults give the 5 jobs of
  r-lib/actions (#1).
