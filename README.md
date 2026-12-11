# kworkflows

Reusable GitHub Actions workflows for the R packages made with
[kpkg.r](https://github.com/kbosirany/kpkg.r): the GitHub equivalent of the
GitLab CI/CD components of
[kci.inrae](https://forge.inrae.fr/kevin.orlando/kci.inrae).

| Workflow           | Job                       | Secrets / permissions     |
|--------------------|---------------------------|---------------------------|
| `r-check.yaml`     | R CMD check, 5 jobs       | none                      |
| `r-coverage.yaml`  | covr, upload to Codecov   | `secrets: inherit`        |
| `r-pkgdown.yaml`   | pkgdown site on gh-pages  | `contents: write`         |
| `r-image.yaml`     | image of the package      | `packages: write`         |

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
    uses: kbosirany/kworkflows/.github/workflows/r-check.yaml@v1.1.0
```

`r-check` takes two lists, as JSON arrays: `os`, the systems tested with R
release (default macOS, Windows, Ubuntu), and `r`, the other versions of R
tested on Ubuntu (default oldrel-1; add R devel with
`r: '["devel", "oldrel-1"]'`). An empty list skips its jobs. For example,
Linux and Windows only:

```yaml
jobs:
  check:
    uses: kbosirany/kworkflows/.github/workflows/r-check.yaml@v1.1.0
    with:
      os: '["ubuntu-latest", "windows-latest"]'
      r: '[]'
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
    uses: kbosirany/kworkflows/.github/workflows/r-coverage.yaml@v1.1.0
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
    uses: kbosirany/kworkflows/.github/workflows/r-pkgdown.yaml@v1.1.0
    # To push the site to the gh-pages branch
    permissions:
      contents: write
```

## A package with its image

`r-image` builds the image of the `Dockerfile` of the package and pushes it
to `ghcr.io/<owner>/<repo>:<branch>`, with the cache of its layers in
`ghcr.io/<owner>/<repo>/cache`. Its output `image` goes to the input
`image` of the other workflows: the job runs in the image. For `r-check`,
only Ubuntu with R release does, in the job `ubuntu-latest (image)`: an
image holds one version of R, on Linux. The other systems and versions of
R stay on the runners, to check that the package works elsewhere.

| Branch                                     | Image                     |
|--------------------------------------------|---------------------------|
| `main`, `dev`                              | built, tag `main`, `dev`  |
| other, DESCRIPTION and Dockerfile as `dev` | the one of `dev`          |
| other, DESCRIPTION or Dockerfile changed   | built, tag of the branch  |

The image must hold R and pandoc, and Quarto for the reports. Declare
`ARG REMOTES_SHA` before the step that installs the remotes of
DESCRIPTION: the build argument changes with their commits.

`.github/workflows/R-CMD-check.yaml`:

```yaml
jobs:
  image:
    uses: kbosirany/kworkflows/.github/workflows/r-image.yaml@v1.1.0
    permissions:
      contents: read
      packages: write
  check:
    needs: image
    uses: kbosirany/kworkflows/.github/workflows/r-check.yaml@v1.1.0
    with:
      image: ${{ needs.image.outputs.image }}
```

Each workflow of the package that uses the image calls `r-image`. They
run at the same time and each one builds from the cache: when nothing
changed, a build only reads it. With
the GitLab components of kci.inrae, the same Dockerfile can serve both
forges.

### Quarto on the other systems

The jobs on the runners (macOS, Windows, the other versions of R, and
`r-coverage` without image) have no Quarto by default. When the Dockerfile
declares its version, they install the same one:

```dockerfile
ARG QUARTO_VERSION=1.11.9
```

The value must be a version number, read as is by
`quarto-dev/quarto-actions/setup`. A Dockerfile elsewhere than at the root
is given with the input `dockerfile` of `r-check` and `r-coverage`, as for
`r-image`.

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
