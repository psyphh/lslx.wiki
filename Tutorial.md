## Installation
To install the [CRAN](https://cran.r-project.org/web/packages/lslx/index.html) version, just simply type
``` r
install.packages("lslx", dependencies = TRUE)
```
You can also install the newest development version on [GitHub](https://github.com/psyphh/lslx) via
``` r
devtools::install_github("psyphh/lslx", 
                          force = TRUE, 
                          dependencies = TRUE,
                          build_vignettes = TRUE)
```
If you have not install package `devtools` before, please install `devtools` first.
For Win users, `Rtools` (https://cran.r-project.org/bin/windows/Rtools/) is required.
For Mac OS users, development tools such as `Xcode` should be installed.

## Learning via Vignettes
Users can learn how to use **lslx** by examples via the build-in vignettes.
* [regression analysis with lasso penalty](https://cran.r-project.org/web/packages/lslx/vignettes/regression-analysis.html)
* [semi-confirmatory factor analysis](https://cran.r-project.org/web/packages/lslx/vignettes/factor-analysis.html)
* [semi-confirmatory structural equation modeling](https://cran.r-project.org/web/packages/lslx/vignettes/structural-equation-modeling.html)
* [semi-confirmatory multi-group factor analysis](https://cran.r-project.org/web/packages/lslx/vignettes/multi-group-analysis.html)
* [semi-confirmatory factor analysis with missing data](https://cran.r-project.org/web/packages/lslx/vignettes/missing-data-analysis.html)

These vignettes can be also retrieved under R environment. 
``` r
vignette("regression-analysis")
vignette("factor-analysis")
vignette("structural-equation-modeling")
vignette("multi-group-analysis")
vignette("missing-data-analysis")
```
