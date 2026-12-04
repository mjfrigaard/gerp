# Code complexity

Test coverage shows which lines run during the tests. It doesn’t show
where the code is hardest to read and change.
[`glockr::glockr_report()`](https://mjfrigaard.github.io/glockr/) fills
that gap: it counts the lines, comments, and cyclomatic complexity of
each source file with [scc](https://github.com/boyter/scc), then checks
which functions are named in `tests/`.

``` r

report <- glockr::glockr_report(rprojroot::find_package_root_file())
```

## Metrics and thresholds

The table below compares each metric to the threshold that raises a
flag.

| Metric                   | Value          | Flag when        |
|:-------------------------|:---------------|:-----------------|
| Source files             | 13             |                  |
| Source lines of code     | 268            |                  |
| Comment %                | 123            | \< 15            |
| Test:Code                | 0.4            | \< 0.5           |
| Untested functions       | 15/26          | \> 30%           |
| Complexity per 100 SLOC  | 18.3           |                  |
| Top 20% complexity share | 57%            |                  |
| Most complex file        | `names.R` (11) | complexity \> 60 |
| Files over 300 SLOC      | 0              | \> 0             |
| DRYness                  | 0.73           | \< 0.6           |

Flags: thin tests; untested functions.

## Most complex files

The table below lists the ten source files with the highest cyclomatic
complexity (the number of independent paths through the code). A short
file near the top is dense; a long one is a candidate to split.

| File               | Code | Comments | Complexity | DRYness |
|:-------------------|-----:|---------:|-----------:|--------:|
| names.R            |   55 |       50 |         11 |    0.66 |
| paths.R            |   44 |       65 |         10 |    0.62 |
| grp_create.R       |   50 |       21 |          7 |    0.76 |
| grp_batch_rename.R |   29 |       23 |          7 |    0.84 |
| headers.R          |   26 |       35 |          7 |    0.71 |
| utils.R            |   28 |       17 |          4 |    0.74 |
| grp_code.R         |    9 |       18 |          3 |    0.85 |
| grp_setup.R        |    8 |       22 |          0 |    0.83 |
| grp_data.R         |    5 |       21 |          0 |    0.81 |
| data.R             |    5 |       28 |          0 |    0.70 |

## Untested functions

Any function or R6 class whose name never appears in a file under
`tests/` is listed below.

- `use_grp_template`
- `grp_confirm`
- `ide_call`
- `symb2abbr`
- `move_num_prefix`
- `clean_stem`
- `copy_result`
- `grp_data`
- `insert_text`
- `grp_dev`
- `check_home_dir`
- `check_nested_proj`
- `proj_criteria`
- `grp_fpath`
- `grp_report`

This list comes from a name match, not line coverage. A function called
only through another function is listed, and so is a Shiny module tested
with `testServer()` under a different name. Use
`covr::package_coverage()` to measure line coverage.

## Reproducing the report

To run the report yourself, install glockr from GitHub and point it at
the package root:

``` r

# install.packages("pak")
pak::pak("mjfrigaard/glockr")
glockr::glockr_report(".")
```

glockr needs `scc` on the `PATH`. If `scc` lives somewhere else, set
`options(glockr.scc_path = "/path/to/scc")`.
