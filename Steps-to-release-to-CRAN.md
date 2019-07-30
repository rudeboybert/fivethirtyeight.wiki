# Preparing CRAN release

- [ ] Make sure that all datasets listed when running `data(package = "fivethirtyeight")` are listed in [master Google Sheet of datasets](https://docs.google.com/spreadsheets/d/1IMWAHNPIDzplafWW6AGnGyHmB1BMjohEw_V5HmT70Gs/edit#gid=840984416) and in list of all datasets on [package webpage](https://fivethirtyeight-r.netlify.com/articles/fivethirtyeight.html).
- [ ] Check if any of the datasets in [master Google Sheet of datasets](https://docs.google.com/spreadsheets/d/1IMWAHNPIDzplafWW6AGnGyHmB1BMjohEw_V5HmT70Gs/edit#gid=840984416) with "DYNAMIC DATA THAT GETS UPDATED?" marked "Y" need to be updated by re-running appropriate `data-raw/process_data_sets_X.R` files 
- [ ] Edit version number in `DESCRIPTION` and `NEWS.md`.

The following steps ensure that all user-contributed vignettes are not included in the package on CRAN, but rather only in the development version on GitHub and on the package [webpage](https://fivethirtyeight-r.netlify.com):

- [ ] Temporarily remove all `.Rmd` vignettes from `vignettes/` except for `fivethirtyeight.Rmd` (includes a detailed list of all data), `tame.Rmd` (TISE article), and `user_contributed_vignettes.Rmd` (how to access user-contributed vignettes).
- [ ] Then clear all non-source files from `vignettes/`, in other words, all `.html` and `.R` files, so that they don't interfere with CRAN submission.
- [ ] Temporarily edit packages in `DESCRIPTION` to reflect above vignette changes. This will keep package dependency bloat down:
    - [ ] Keep the following packages needed for all `@Examples` in help files and the `fivethirtyeight`, `tame`, and `user_contributed_vignettes` vignettes. As of v0.5.0, these include: `ggplot2, dplyr, tidyr, readr, tibble, lubridate, stringr, janitor, knitr, gridExtra, ggthemes, scales, broom, magrittr, rmarkdown`
    - [ ] Temporarily remove the following packages used in all other vignettes. As of v0.5.0, these include: `slam (>= 0.1-42), highcharter (>= 0.7), tidytext, textdata, hunspell, fmsb, wordcloud, corrplot, ggraph, igraph`

Standard package steps:

- [ ] Do one final check
- [ ] Run the following `devtools` functions: `spell_check()`, `check_rhub()`, `check_win_devel()`, and `check_win_release()`. You'll eventually be asked if you ran them when publishing release via `devtools::release()`
- [ ] Update `cran-comments.md`.

# After CRAN release

- [x] Tag version in GitHub releases
- [x] Return temporarily removed vignettes
- [x] Return packages removed from `DESCRIPTION`
- [x] Edit version number in `DESCRIPTION` and `NEWS.md`
