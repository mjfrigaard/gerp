# Code complexity

Test coverage shows which lines run during the tests. It doesn’t show
where the code is hardest to read and change.
[`glockr::glockr_report()`](https://mjfrigaard.github.io/glockr/) fills
that gap: it counts the lines, comments, and cyclomatic complexity of
each source file with [`scc`](https://github.com/boyter/scc), then
checks which functions are named in `tests/`.

``` r

report <- glockr::glockr_report("..")
report
#> <glockr_report> gerp (R pkg)
#> Source:     13 files, 268 SLOC, 123% comments
#> Tests:      test:code 0.4, 15/26 functions never named in tests
#> Complexity: 18.3 per 100 SLOC; top 20% of files hold 57%
#> Hotspot:    names.R (11)
#> DRYness:    0.73
#> Untested:   use_grp_template, grp_confirm, ide_call, symb2abbr, move_num_prefix, clean_stem, copy_result, grp_data, insert_text, grp_fpath, check_home_dir, check_nested_proj, proj_criteria, grp_dev, grp_report
#> Flags:      thin tests; untested functions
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

The table below lists the source files from the highest cyclomatic
complexity (the number of independent paths through the code) to the
lowest. `names.R` sits near the top because it holds
[`grp_name()`](https://mjfrigaard.github.io/gerp/reference/grp_name.md)
and
[`grp_fname()`](https://mjfrigaard.github.io/gerp/reference/grp_fname.md)
and their helpers, which loop over symbols, handle numeric prefixes, and
branch on abbreviation and clipboard options.

| File               | Code | Comments | Complexity | Complexity per 100 lines | DRYness |
|:-------------------|-----:|---------:|-----------:|-------------------------:|--------:|
| names.R            |   55 |       50 |         11 |                     20.0 |    0.66 |
| paths.R            |   44 |       65 |         10 |                     22.7 |    0.62 |
| grp_create.R       |   50 |       21 |          7 |                     14.0 |    0.76 |
| grp_batch_rename.R |   29 |       23 |          7 |                     24.1 |    0.84 |
| headers.R          |   26 |       35 |          7 |                     26.9 |    0.71 |
| utils.R            |   28 |       17 |          4 |                     14.3 |    0.74 |
| grp_code.R         |    9 |       18 |          3 |                     33.3 |    0.85 |
| grp_setup.R        |    8 |       22 |          0 |                      0.0 |    0.83 |
| grp_data.R         |    5 |       21 |          0 |                      0.0 |    0.81 |
| data.R             |    5 |       28 |          0 |                      0.0 |    0.70 |
| grp_dev.R          |    4 |       14 |          0 |                      0.0 |    0.78 |
| grp_report.R       |    4 |       15 |          0 |                      0.0 |    0.79 |
| gerp-package.R     |    1 |        1 |          0 |                      0.0 |    1.00 |

## Untested functions

Any function whose name never appears in a file under `tests/` is listed
below.

- `use_grp_template`
- `grp_confirm`
- `ide_call`
- `symb2abbr`
- `move_num_prefix`
- `clean_stem`
- `copy_result`
- `grp_data`
- `insert_text`
- `grp_fpath`
- `check_home_dir`
- `check_nested_proj`
- `proj_criteria`
- `grp_dev`
- `grp_report`

This list comes from a name match, not line coverage. See
[`vignette("code-health")`](https://mjfrigaard.github.io/gerp/articles/code-health.md)
for line coverage with `covr`.

## Reproducing the report

To run the report yourself, install `glockr` from GitHub and point it at
the package root:

``` r

# install.packages("pak")
pak::pak("mjfrigaard/glockr")
glockr::glockr_report(".")
```

`glockr` needs `scc` on the `PATH`. If `scc` lives somewhere else, set
`options(glockr.scc_path = "/path/to/scc")`.
