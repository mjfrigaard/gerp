# Code health

## Tests

The unit tests (`testthat`) are in `tests/testthat/`, one test file for
each file in `R/`. The tests cover the naming helpers, the path helpers,
the batch rename, and the project scaffold functions. They mock nothing;
`withr` supplies temporary directories and options so the scaffold tests
never write outside a temporary folder.

Run the tests, then measure line coverage with `covr`:

``` r

testthat::test_local("..", reporter = "summary", stop_on_failure = FALSE)
#> batch-rename: ......
#> names: ................
#> paths: ...........
#> scaffold: ......
#> 
#> ══ DONE ════════════════════════════════════════════════════════════════════════
```

``` r

cov <- covr::package_coverage("..")
cov
#> gerp Coverage: 82.66%
#> R/paths.R: 51.72%
#> R/utils.R: 66.67%
#> R/grp_create.R: 86.11%
#> R/grp_batch_rename.R: 90.48%
#> R/names.R: 90.91%
#> R/grp_code.R: 100.00%
#> R/grp_data.R: 100.00%
#> R/grp_dev.R: 100.00%
#> R/grp_report.R: 100.00%
#> R/grp_setup.R: 100.00%
#> R/headers.R: 100.00%
```

``` r

covr::zero_coverage(cov)
#>                 filename         functions line value
#> 11  R/grp_batch_rename.R  grp_batch_rename   40     0
#> 12  R/grp_batch_rename.R  grp_batch_rename   41     0
#> 44        R/grp_create.R        grp_create   39     0
#> 45        R/grp_create.R        grp_create   40     0
#> 46        R/grp_create.R        grp_create   41     0
#> 51        R/grp_create.R    check_home_dir   52     0
#> 58        R/grp_create.R check_nested_proj   65     0
#> 110            R/names.R       copy_result   51     0
#> 111            R/names.R       copy_result   52     0
#> 112            R/names.R       copy_result   53     0
#> 132            R/paths.R          grp_path   26     0
#> 133            R/paths.R          grp_path   27     0
#> 137            R/paths.R          grp_root   52     0
#> 138            R/paths.R          grp_root   53     0
#> 140            R/paths.R         grp_fpath   73     0
#> 141            R/paths.R         grp_fpath   74     0
#> 142            R/paths.R         grp_fpath   75     0
#> 143            R/paths.R         grp_fpath   77     0
#> 144            R/paths.R         grp_fpath   78     0
#> 145            R/paths.R         grp_fpath   79     0
#> 146            R/paths.R         grp_fpath   80     0
#> 147            R/paths.R         grp_fpath   82     0
#> 151            R/paths.R      grp_lkp_path  105     0
#> 152            R/paths.R      grp_lkp_path  106     0
#> 167            R/utils.R       grp_confirm   30     0
#> 168            R/utils.R       grp_confirm   31     0
#> 169            R/utils.R       grp_confirm   32     0
#> 170            R/utils.R       grp_confirm   33     0
#> 171            R/utils.R       grp_confirm   36     0
#> 172            R/utils.R       grp_confirm   37     0
```

Write the coverage as a markdown table:

``` r

cat(covr::coverage_to_markdown(cov), sep = "\n")
```

| File                 | Coverage |
|:---------------------|---------:|
| Total                |   82.66% |
| R/grp_batch_rename.R |   90.48% |
| R/grp_code.R         |  100.00% |
| R/grp_create.R       |   86.11% |
| R/grp_data.R         |  100.00% |
| R/grp_dev.R          |  100.00% |
| R/grp_report.R       |  100.00% |
| R/grp_setup.R        |  100.00% |
| R/headers.R          |  100.00% |
| R/names.R            |   90.91% |
| R/paths.R            |   51.72% |
| R/utils.R            |   66.67% |

Add branch coverage to see which branches of each `if` and
[`switch()`](https://rdrr.io/r/base/switch.html) the tests take:

``` r

options(covr.branch_coverage = TRUE)
cov <- covr::package_coverage("..")
```

``` r

knitr::kable(covr::tally_coverage(cov, by = "branch"), row.names = FALSE)
```

| filename             | functions         | line | column | branch | label | value |
|:---------------------|:------------------|-----:|-------:|-------:|:------|------:|
| R/grp_batch_rename.R | grp_batch_rename  |   28 |      3 |      1 | TRUE  |     1 |
| R/grp_batch_rename.R | grp_batch_rename  |   28 |      3 |      2 | FALSE |     3 |
| R/grp_batch_rename.R | grp_batch_rename  |   33 |      3 |      1 | TRUE  |     1 |
| R/grp_batch_rename.R | grp_batch_rename  |   33 |      3 |      2 | FALSE |     2 |
| R/grp_batch_rename.R | grp_batch_rename  |   39 |      3 |      1 | TRUE  |     0 |
| R/grp_batch_rename.R | grp_batch_rename  |   39 |      3 |      2 | FALSE |     2 |
| R/grp_batch_rename.R | grp_batch_rename  |   49 |      3 |      1 | TRUE  |     1 |
| R/grp_batch_rename.R | grp_batch_rename  |   49 |      3 |      2 | FALSE |     1 |
| R/grp_code.R         | grp_code          |   20 |     13 |      1 | TRUE  |     2 |
| R/grp_code.R         | grp_code          |   20 |     13 |      2 | FALSE |     1 |
| R/grp_create.R       | grp_create        |   21 |      3 |      1 | TRUE  |     1 |
| R/grp_create.R       | grp_create        |   21 |      3 |      2 | FALSE |     2 |
| R/grp_create.R       | grp_create        |   38 |      3 |      1 | TRUE  |     0 |
| R/grp_create.R       | grp_create        |   38 |      3 |      2 | FALSE |     2 |
| R/grp_create.R       | grp_create        |   40 |      5 |      1 | TRUE  |     0 |
| R/grp_create.R       | grp_create        |   40 |      5 |      2 | FALSE |     0 |
| R/grp_create.R       | check_home_dir    |   50 |      3 |      1 | TRUE  |     0 |
| R/grp_create.R       | check_home_dir    |   50 |      3 |      2 | FALSE |     2 |
| R/grp_create.R       | check_nested_proj |   63 |      3 |      1 | TRUE  |     0 |
| R/grp_create.R       | check_nested_proj |   63 |      3 |      2 | FALSE |     2 |
| R/headers.R          | grp_sect          |   47 |      3 |      1 | TRUE  |     1 |
| R/headers.R          | grp_sect          |   47 |      3 |      2 | FALSE |     3 |
| R/headers.R          | insert_text       |   59 |      3 |      1 | TRUE  |     4 |
| R/headers.R          | insert_text       |   59 |      3 |      2 | FALSE |     0 |
| R/names.R            | move_num_prefix   |   27 |      3 |      1 | TRUE  |     1 |
| R/names.R            | move_num_prefix   |   27 |      3 |      2 | FALSE |    12 |
| R/names.R            | move_num_prefix   |   31 |      3 |      1 | TRUE  |     9 |
| R/names.R            | move_num_prefix   |   31 |      3 |      2 | FALSE |     3 |
| R/names.R            | copy_result       |   50 |      3 |      1 | TRUE  |     0 |
| R/names.R            | copy_result       |   50 |      3 |      2 | FALSE |    18 |
| R/names.R            | grp_name          |   81 |      3 |      1 | TRUE  |     1 |
| R/names.R            | grp_name          |   81 |      3 |      2 | FALSE |    11 |
| R/names.R            | grp_fname         |  108 |     13 |      1 | TRUE  |     1 |
| R/names.R            | grp_fname         |  108 |     13 |      2 | FALSE |     5 |
| R/paths.R            | grp_path          |   21 |     10 |      1 | abs   |     1 |
| R/paths.R            | grp_path          |   21 |     10 |      2 | rel   |     1 |
| R/paths.R            | grp_path          |   21 |     10 |      3 |       |     0 |
| R/paths.R            | grp_path          |   25 |      3 |      1 | TRUE  |     0 |
| R/paths.R            | grp_path          |   25 |      3 |      2 | FALSE |     2 |
| R/paths.R            | grp_root          |   51 |      3 |      1 | TRUE  |     0 |
| R/paths.R            | grp_root          |   51 |      3 |      2 | FALSE |     1 |
| R/paths.R            | grp_fpath         |   74 |      3 |      1 | TRUE  |     0 |
| R/paths.R            | grp_fpath         |   74 |      3 |      2 | FALSE |     0 |
| R/paths.R            | grp_fpath         |   78 |      3 |      1 | TRUE  |     0 |
| R/paths.R            | grp_fpath         |   78 |      3 |      2 | FALSE |     0 |
| R/paths.R            | grp_lkp_path      |  104 |      3 |      1 | TRUE  |     0 |
| R/paths.R            | grp_lkp_path      |  104 |      3 |      2 | FALSE |     1 |
| R/utils.R            | use_grp_template  |   11 |      3 |      1 | TRUE  |     1 |
| R/utils.R            | use_grp_template  |   11 |      3 |      2 | FALSE |    39 |
| R/utils.R            | grp_confirm       |   30 |      3 |      1 | TRUE  |     0 |
| R/utils.R            | grp_confirm       |   30 |      3 |      2 | FALSE |     0 |

[`vignette("code-complexity")`](https://mjfrigaard.github.io/gerp/articles/code-complexity.md)
covers the size and complexity of the code.
