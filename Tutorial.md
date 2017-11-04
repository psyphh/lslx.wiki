## Installation
To install the [CRAN](https://cran.r-project.org/web/packages/lslx/index.html) version, just simply type
``` r
install.packages("lslx", dependencies = TRUE)
```

## Usage
`lslx` is an R6ClassGenerator for constructing an `lslx` object that has methods for fitting semi-confirmatory SEM. In a simplest case, the use of `lslx` involves three major steps
1. Initialize a new `lslx` object by specifying a model and importing a data set.
``` r
r6_lslx <- lslx$new(model, data)
```
2. Fit the specified model to the imported data with specified fitting control.
``` r
r6_lslx$fit(penalty_method, lambda_grid, delta_grid)
```
3. Summarize the fitting results with specified selector.
``` r
r6_lslx$summarize(selector)
```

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
