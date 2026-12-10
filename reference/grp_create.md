# Create a new good enough R project

Create a new 'good enough' project folder with all the gerp files and
folders
([`grp_setup()`](https://mjfrigaard.github.io/gerp/reference/grp_setup.md),
[`grp_code()`](https://mjfrigaard.github.io/gerp/reference/grp_code.md),
[`grp_data()`](https://mjfrigaard.github.io/gerp/reference/grp_data.md),
[`grp_dev()`](https://mjfrigaard.github.io/gerp/reference/grp_dev.md),
[`grp_report()`](https://mjfrigaard.github.io/gerp/reference/grp_report.md)),
a `README.Rmd`, and an `.Rproj` file. The project is opened in RStudio
or Positron when `open = TRUE`.

## Usage

``` r
grp_create(path, open = interactive())
```

## Arguments

- path:

  path to the new project folder (must not exist)

- open:

  logical, open the new project?

## Value

`path` (invisibly)

## Examples

``` r
tmp <- file.path(tempdir(), "my-project")
grp_create(tmp, open = FALSE)
#> ✔ Creating /tmp/Rtmp7Ld2Le/my-project
#> ✔ Writing /tmp/Rtmp7Ld2Le/my-project/changelog.md
#> ✔ Writing /tmp/Rtmp7Ld2Le/my-project/CITATION
#> ✔ Writing /tmp/Rtmp7Ld2Le/my-project/requirements.md
#> ✔ Writing /tmp/Rtmp7Ld2Le/my-project/LICENSE
#> ✔ Writing /tmp/Rtmp7Ld2Le/my-project/R/import.R
#> ✔ Writing /tmp/Rtmp7Ld2Le/my-project/R/tidy.R
#> ✔ Writing /tmp/Rtmp7Ld2Le/my-project/R/wrangle.R
#> ✔ Writing /tmp/Rtmp7Ld2Le/my-project/R/visualize.R
#> ✔ Writing /tmp/Rtmp7Ld2Le/my-project/R/model.R
#> ✔ Writing /tmp/Rtmp7Ld2Le/my-project/R/data.R
#> ✔ Writing /tmp/Rtmp7Ld2Le/my-project/data.md
#> ✔ Writing /tmp/Rtmp7Ld2Le/my-project/dev/notebook.Rmd
#> ✔ Writing /tmp/Rtmp7Ld2Le/my-project/report/manuscript.Rmd
#> ✔ Writing /tmp/Rtmp7Ld2Le/my-project/README.Rmd
#> ✔ Writing /tmp/Rtmp7Ld2Le/my-project/my-project.Rproj
```
