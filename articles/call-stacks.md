# Call stacks

Most gerp functions write one template and stop. Two of them do more:
[`grp_create()`](https://mjfrigaard.github.io/gerp/reference/grp_create.md)
builds a whole project, and
[`grp_batch_rename()`](https://mjfrigaard.github.io/gerp/reference/grp_batch_rename.md)
renames every file in a folder. This article shows how each one connects
to the helpers in `R/`.

The trees below come from
[`stackcallr`](https://mjfrigaard.github.io/stackcallr/).
`call_tree_dir()` parses the files in `R/` without running them.

## grp_create()

[`grp_create()`](https://mjfrigaard.github.io/gerp/reference/grp_create.md)
checks the path first. `check_home_dir()` asks before it creates a
project in the home folder, and `check_nested_proj()` asks before it
creates one inside another project. Then the five folder functions each
write their templates, and `ide_call()` opens the new project in RStudio
or Positron.

``` r

stackcallr::call_tree_dir("../R", root = "grp_create")
```

    █─grp_create
    ├─█─check_home_dir
    │ └─grp_confirm
    ├─█─check_nested_proj
    │ ├─proj_criteria
    │ └─grp_confirm
    ├─█─grp_setup
    │ └─use_grp_template
    ├─█─grp_code
    │ └─use_grp_template
    ├─█─grp_data
    │ └─use_grp_template
    ├─█─grp_dev
    │ └─use_grp_template
    ├─█─grp_report
    │ └─use_grp_template
    ├─use_grp_template
    └─ide_call

The five folder functions
([`grp_setup()`](https://mjfrigaard.github.io/gerp/reference/grp_setup.md),
[`grp_code()`](https://mjfrigaard.github.io/gerp/reference/grp_code.md),
[`grp_data()`](https://mjfrigaard.github.io/gerp/reference/grp_data.md),
[`grp_dev()`](https://mjfrigaard.github.io/gerp/reference/grp_dev.md),
and
[`grp_report()`](https://mjfrigaard.github.io/gerp/reference/grp_report.md))
have the same one step tree. Each one calls `use_grp_template()`:

``` r

stackcallr::call_tree_dir("../R", root = "grp_setup")
```

    █─grp_setup
    └─use_grp_template

## grp_batch_rename()

[`grp_batch_rename()`](https://mjfrigaard.github.io/gerp/reference/grp_batch_rename.md)
reads the file dates with `fs`, then passes the names to
[`grp_fname()`](https://mjfrigaard.github.io/gerp/reference/grp_fname.md).
[`grp_fname()`](https://mjfrigaard.github.io/gerp/reference/grp_fname.md)
cleans each name with `clean_stem()` and adds the date prefix. Its last
step, `copy_result()`, copies a single name to the clipboard;
[`grp_batch_rename()`](https://mjfrigaard.github.io/gerp/reference/grp_batch_rename.md)
turns that off with `clip = FALSE`.

``` r

stackcallr::call_tree_dir("../R", root = "grp_batch_rename")
```

    █─grp_batch_rename
    └─█─grp_fname
      ├─clean_stem
      └─copy_result

The [Batch renaming
files](https://mjfrigaard.github.io/gerp/articles/batch-rename.md)
article shows
[`grp_batch_rename()`](https://mjfrigaard.github.io/gerp/reference/grp_batch_rename.md)
at work on a folder.
