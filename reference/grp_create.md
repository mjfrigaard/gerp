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
#> ✔ Creating /tmp/Rtmp9p9xsv/my-project
#> ✔ Writing /tmp/Rtmp9p9xsv/my-project/changelog.md
#> ✔ Writing /tmp/Rtmp9p9xsv/my-project/CITATION
#> ✔ Writing /tmp/Rtmp9p9xsv/my-project/requirements.md
#> ✔ Writing /tmp/Rtmp9p9xsv/my-project/LICENSE
#> ✔ Writing /tmp/Rtmp9p9xsv/my-project/R/import.R
#> ✔ Writing /tmp/Rtmp9p9xsv/my-project/R/tidy.R
#> ✔ Writing /tmp/Rtmp9p9xsv/my-project/R/wrangle.R
#> ✔ Writing /tmp/Rtmp9p9xsv/my-project/R/visualize.R
#> ✔ Writing /tmp/Rtmp9p9xsv/my-project/R/model.R
#> ✔ Writing /tmp/Rtmp9p9xsv/my-project/R/data.R
#> ✔ Writing /tmp/Rtmp9p9xsv/my-project/data.md
#> ✔ Writing /tmp/Rtmp9p9xsv/my-project/dev/notebook.Rmd
#> ✔ Writing /tmp/Rtmp9p9xsv/my-project/report/manuscript.Rmd
#> ✔ Writing /tmp/Rtmp9p9xsv/my-project/README.Rmd
#> ✔ Writing /tmp/Rtmp9p9xsv/my-project/my-project.Rproj
```
