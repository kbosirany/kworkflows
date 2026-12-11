# kworkflows (archived)

The reusable GitHub Actions workflows for the R packages made with
kpkg.r now live in [kpkg.r](https://github.com/kbosirany/kpkg.r) itself,
in `.github/workflows/`, and are called at a tag of kpkg.r
(kbosirany/kpkg.r#17). This repository is archived: it receives no
change any more.

Documentation of the workflows, their inputs and their contract:
[`vignette("ci")` of kpkg.r](https://kbosirany.github.io/kpkg.r/articles/ci.html).

## Moving a package

kpkg.r 0.3.0 holds the workflows of kworkflows 1.3.0 unchanged: in each
calling workflow of the package, only the `uses:` line changes.

```diff
-    uses: kbosirany/kworkflows/.github/workflows/r-check.yaml@v1.3.0
+    uses: kbosirany/kpkg.r/.github/workflows/r-check.yaml@v0.3.0
```

The same for `r-coverage`, `r-image` and `r-pkgdown`. Or let kpkg.r
rewrite the files:

```r
kpkg.r::use_kpkg_github(overwrite = TRUE)
```

## Old tags

The tags `v1.0.0` to `v1.3.0` stay as they are, with their own README.
