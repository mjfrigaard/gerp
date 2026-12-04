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
#> ✔ Creating /tmp/RtmppnetdC/my-project
#> ✔ Writing /tmp/RtmppnetdC/my-project/changelog.md
#> ✔ Writing /tmp/RtmppnetdC/my-project/CITATION
#> ✔ Writing /tmp/RtmppnetdC/my-project/requirements.md
#> ✔ Writing /tmp/RtmppnetdC/my-project/LICENSE
#> ✔ Writing /tmp/RtmppnetdC/my-project/R/import.R
#> ✔ Writing /tmp/RtmppnetdC/my-project/R/tidy.R
#> ✔ Writing /tmp/RtmppnetdC/my-project/R/wrangle.R
#> ✔ Writing /tmp/RtmppnetdC/my-project/R/visualize.R
#> ✔ Writing /tmp/RtmppnetdC/my-project/R/model.R
#> ✔ Writing /tmp/RtmppnetdC/my-project/R/data.R
#> ✔ Writing /tmp/RtmppnetdC/my-project/data.md
#> ✔ Writing /tmp/RtmppnetdC/my-project/dev/notebook.Rmd
#> ✔ Writing /tmp/RtmppnetdC/my-project/report/manuscript.Rmd
#> ✔ Writing /tmp/RtmppnetdC/my-project/README.Rmd
#> ✔ Writing /tmp/RtmppnetdC/my-project/my-project.Rproj
```
