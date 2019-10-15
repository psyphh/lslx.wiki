## ver.0.6.9
* Release on October 15, 2019
* New Features
  * speed up!!!
  * support a double regularizer
* Issues 
  * waiting for reporting


## ver.0.6.8
* Release on July 24, 2019
* The serious bug in ver.0.6.7 is fixed.

## ver.0.6.7
* Release on July 9, 2019
* New Features
  * support ordinal data SEM with delta parameterization
* Issues 
  * A serious bug for ordinal data with the same response categories. Please use the GitHub version.

## ver.0.6.6
* Release on May 2, 2019
* Add accepted JSS paper as long vignette
* Issues 
  * waiting for reporting

## ver.0.6.5
* Release on April 8, 2019
* New Features
  * support valid post-selection inference methods in `$test_coefficient()` and `$summarize()` methods, including `polyhedral` and `scheffe` methods
* Restructuring `lslx` Class
  * Construct `prelslx` as parent class for `lslx`
* Issues 
  * waiting for reporting

## ver.0.6.4
* Release on November 10, 2018
* New Features
  * support new fitting functions in `$fit()` method, including `uls` (unweighted least squares), `dwls` (diagonally weighted least squares), and `wls` (weighted least squares)
* Issues 
  * waiting for reporting

## ver.0.6.3
* Release on August 9, 2018
* New Features
  * S3 interface for `lslx` object, including a wrapper function `plsem()` and related S3 methods
  * support basic `lavaan` operators, including `~`, `=~`, and `~~` 
  * support (preliminary) post-selection inference method
  * support automatic initialization of `lambda_grid` and `delta_grid`
* Syntax Modification
  * simple numeric prefix in model syntax will be interpreted as `fix()`
* Renaming
  * `$plot_fit_indice()`/`$extract_fit_indice()` -> `$plot_fit_index()`/`$extract_fit_index()`
  * `$extract_coefficient_matrice()` -> `$extract_coefficient_matrix()`
  * `$extract_expected_fisher()`/`$extract_observed_fisher()` -> `$extract_expected_information()`/`$extract_observed_information()`
* Issues 
  * waiting for reporting

## ver.0.6.2
* Release on March 5, 2018
* New Features
  * `$print()` method for printing lslx object.
* Issues 
  * waiting for reporting

## ver.0.6.1
* Release on January 17, 2018
* New Features
  * `$free_block()`/`$fix_block()`/`$penalize_block()` methods for FREE/FIX/PENALIZE coefficients in the given block.
* Issues 
  * waiting for reporting

## ver.0.6.0
* Release on November 4, 2017
* Features
  * fits semi-confirmatory SEM via PL with lasso or MCP 
  * sandwich standard error and mean-adjusted test statistic
  * two-step method with auxiliary variables for missing data
  * multi-group analysis with reference and increment components
* Issues 
  * waiting for reporting
