# kworkflows

Reusable GitHub Actions workflows for the R packages made with
[kpkg.r](https://github.com/kbosirany/kpkg.r): the GitHub equivalent of the
GitLab CI/CD components of
[kci.inrae](https://forge.inrae.fr/kevin.orlando/kci.inrae).

| Workflow           | Job                       | Secrets / permissions     |
|--------------------|---------------------------|---------------------------|
| `r-check.yaml`     | R CMD check, 5 systems    | none                      |
| `r-coverage.yaml`  | covr, upload to Codecov   | `secrets: inherit`        |
| `r-pkgdown.yaml`   | pkgdown site on gh-pages  | `contents: write`         |

## Usage

`kpkg.r::use_kpkg_github()` writes these files in the package. Each one
only calls a workflow, at a tag: a new version of kworkflows reaches the
package when its tag is changed.

`.github/workflows/R-CMD-check.yaml`:

```yaml
on:
  push:
    branches: [main, dev]
  pull_request:

name: R-CMD-check

permissions: read-all

jobs:
  check:
    uses: kbosirany/kworkflows/.github/workflows/r-check.yaml@v1.0.0
```

`.github/workflows/test-coverage.yaml`:

```yaml
on:
  push:
    branches: [main, dev]
  pull_request:

name: test-coverage

permissions: read-all

jobs:
  coverage:
    uses: kbosirany/kworkflows/.github/workflows/r-coverage.yaml@v1.0.0
    # The token of Codecov, CODECOV_TOKEN, see https://app.codecov.io
    secrets: inherit
```

`.github/workflows/pkgdown.yaml`:

```yaml
on:
  push:
    branches: [main, dev]
  pull_request:
  release:
    types: [published]
  workflow_dispatch:

name: pkgdown

permissions: read-all

jobs:
  pkgdown:
    uses: kbosirany/kworkflows/.github/workflows/r-pkgdown.yaml@v1.0.0
    # To push the site to the gh-pages branch
    permissions:
      contents: write
```

## The site: `dev/build_site.R`

`r-pkgdown` runs `dev/build_site.R` when the package has it, else
`pkgdown::build_site()`. The script is the place to render the Quarto
reports and presentations with
[quarto.r](https://forge.inrae.fr/umr-g-eau/quarto.r), with the arguments
of the package. Contract, the same as on GitLab:

- `KPKG_DEST`: folder where the script must write the site (`docs`);
- `PKGDOWN_DEV_MODE`: `release` on main, `devel` on dev, read by pkgdown
  (the site of dev goes in `<KPKG_DEST>/dev`).

Example:

```r
quarto.r::build_site(
  path_site = Sys.getenv("KPKG_DEST", "docs"),
  new_process = FALSE
)
```

## Versions

Tags `vX.Y.Z`; a change of a job name, a secret or the contract is a new
major version. See [NEWS.md](NEWS.md).
