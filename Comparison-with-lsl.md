Comparison with lsl Package
================

**lsl** is an old package for fitting semi-confirmatory structural equation modeling (SEM) via penalized likelihood (PL). It implements a expectation-conditional maximization (ECM) algorithm to optimize penalized criteria. **lsl** can be seen as a predecessor of **lslx**. However, the interface and functionality of **lslx** are much improved.

In this document, we try to compare the fitting results made by **lslx** and **lsl**. Since the two packages target the same optimization problem, their results should be quite similar. Our experiments show that

-   **lslx** and **lsl** yield numerically the same result if only regression-type coefficients (e.g., loadings or path coefficients) are penalized;

-   **lslx** and **lsl** yield slightly different results if covariance-type coefficients are penalized.

One possible explanation for the inconsistency under penalized covariance is that the ECM uses different parameterization for the variance coefficients. The ECM estimates conditional variances instead of variances. Due to the fact that PL is not invariant under reparameterization, the two packages may result in inconsistent estimates. However, the inconsistency is quite small. By examining the sub-gradient of objective function, we can also see that the optimizer made by **lslx** satisfies the first-order condition. Therefore, we may conclude that **lslx** can properly find optimizers, at least in the following two examples.

Comparison 1: Semi-Confirmatory Factor Analysis
-----------------------------------------------

In the first comparison, we consider the example of semi-confirmatory factor analysis for the data of Holzinger and Swineford (1939).

### Syntax for Analysis

We first compare the syntax of **lslx** and **lsl** for conducting analysis. The code of **lslx** is

``` r
library(lslx)
model <-
'
visual  :=> fix(1)* x1 + x2 + x3
textual :=> fix(1)* x4 + x5 + x6
speed   :=> fix(1)* x7 + x8 + x9
visual  :~> x4 + x5 + x6 + x7 + x8 + x9
textual :~> x1 + x2 + x3 + x7 + x8 + x9
speed   :~> x1 + x2 + x3 + x4 + x5 + x6
'

r6_lslx <- lslx$new(model = model,
                    data = lavaan::HolzingerSwineford1939,
                    verbose = FALSE)

r6_lslx$fit(penalty_method = "mcp",
            lambda_grid = seq(.01, .3, .01),
            delta_grid = 5,
            verbose = FALSE)
```

Then we present the code of **lslx**

``` r
library(lsl)
lambda <- matrix(NA, 9, 3)
lambda[c(1, 2, 3), 1] <- lambda[c(4, 5, 6), 2] <- lambda[c(7, 8, 9), 3] <- 1

rc_sem <- lslSEM()
rc_sem$input(raw = lavaan::HolzingerSwineford1939)
rc_sem$specify(pattern = list(lambda = lambda))
rc_sem$learn(penalty = list(type = "mcp", 
                            gamma = seq(.01, .3, .01), 
                            delta = 5), 
             variable = 7:15)
```

Both **lslx** and **lsl** adopts encapsulation object-oriented programming paradign. However, model specification in **lsl** relies on matrices, which may not be user-friendly for most SEM users. Furthermore, the user interface of **lsl** seems to be "annoying": it requires users specify their model and data in multiple stages. Note that in **lsl** (1) the first freely estimated loading of each latent factor will be automatically fixed to one; (2) the regularization parameter for controlling penalty level is `gamma`.

### Fitting Results

To compare the fitting results, we first examine the values of objective function across penalty levels

``` r
objective_value_lsl <- rc_sem$structure$overall["dpl", ,"dt=5"]
objective_value_lslx <- rev(sapply(r6_lslx$get_fitting()$fitted_result$numerical_condition,
                              FUN = function(x) {getElement(x, "objective_value")}))
objective_value_lsl - objective_value_lslx
```

          gm=0.01       gm=0.02       gm=0.03       gm=0.04       gm=0.05       gm=0.06       gm=0.07 
     6.055345e-04  8.237162e-04 -1.008275e-05  3.124397e-05  2.833750e-05  2.816421e-05  2.222641e-05 
          gm=0.08       gm=0.09        gm=0.1       gm=0.11       gm=0.12       gm=0.13       gm=0.14 
    -3.039909e-07  7.984794e-06  2.678518e-05  1.804729e-05  4.043030e-05  4.228635e-05  4.421603e-05 
          gm=0.15       gm=0.16       gm=0.17       gm=0.18       gm=0.19        gm=0.2       gm=0.21 
     4.536633e-05  4.664384e-05  4.788087e-05  4.924043e-05  5.065783e-05  5.236487e-05  5.378993e-05 
          gm=0.22       gm=0.23       gm=0.24       gm=0.25       gm=0.26       gm=0.27       gm=0.28 
     5.366376e-05  5.442359e-05  5.531608e-05  5.564787e-05  5.603743e-05  5.646678e-05  5.689908e-05 
          gm=0.29        gm=0.3 
     5.751930e-05  5.771056e-05 

We can see that the two packages result in numerically the same objective function values across all the penalty levels.

Now we compare the values of coefficient estimate. Here, we only focus on factor loadings. The estimated loadings made by **lslx** can be easily extracted by `$extract_coefficient_matrice()` method

``` r
r6_lslx$extract_coefficient_matrice(selector = "bic", 
                                    block = "y<-f")
```

    $G
           visual    textual     speed
    x1  1.0000000  0.0000000 0.0000000
    x2  0.5784151  0.0000000 0.0000000
    x3  0.8547502 -0.1347790 0.0000000
    x4  0.0000000  1.0000000 0.0000000
    x5 -0.1119434  1.1774066 0.0000000
    x6  0.0000000  0.9243012 0.0000000
    x7 -0.0845313  0.0000000 1.0000000
    x8  0.0000000  0.0000000 1.1000429
    x9  0.3727017  0.0000000 0.6722501

**lsl** has no build-in method to extract coefficient matrice. We can only use `$summarize()` method with `type = "individual"` to see the coefficient estimate.

``` r
rc_sem$summarize(type = "individual")
```

                aic optimal bic optimal
    lambda[2,1]  0.86617092  0.57932668
    lambda[3,1]  1.07119133  0.85683394
    lambda[4,1]  0.00000000  0.00000000
    lambda[5,1] -0.15739326 -0.11213457
    lambda[6,1]  0.04235684  0.00000000
    lambda[7,1] -0.39440087 -0.08596938
    lambda[8,1]  0.00000000  0.00000000
    lambda[9,1]  0.42855962  0.37256267
    lambda[1,2]  0.19354213  0.00000000
    lambda[2,2]  0.00000000  0.00000000
    lambda[3,2] -0.08944747 -0.13556329
    lambda[5,2]  1.17310219  1.17753422
    lambda[6,2]  0.90949140  0.92430668
    lambda[7,2]  0.00000000  0.00000000
    lambda[8,2] -0.05618693  0.00000000
    lambda[9,2]  0.00000000  0.00000000
    lambda[1,3]  0.00000000  0.00000000
    lambda[2,3] -0.16331912  0.00000000
    lambda[3,3]  0.00000000  0.00000000
    lambda[4,3]  0.00000000  0.00000000
    lambda[5,3]  0.00000000  0.00000000
    lambda[6,3]  0.00000000  0.00000000
    lambda[8,3]  0.87017644  1.09587581
    lambda[9,3]  0.56321456  0.67113242
    psi[1,1]     0.68463463  0.58583084
    psi[2,2]     1.04156661  1.11841075
    psi[3,3]     0.71088698  0.76753846
    psi[4,4]     0.37836779  0.38138307
    psi[5,5]     0.40741040  0.41010137
    psi[6,6]     0.36670382  0.36426797
    psi[7,7]     0.58474696  0.70388842
    psi[8,8]     0.48724094  0.41557921
    psi[9,9]     0.55212276  0.56339947
    phi[1,1]     0.53386149  0.79846119
    phi[2,1]     0.28297149  0.44021846
    phi[3,1]     0.27702298  0.21177275
    phi[2,2]     0.97952426  0.97862149
    phi[3,2]     0.26297895  0.16412535
    phi[3,3]     0.73918001  0.50777582
    nu[1,1]      4.93576966  4.93576966
    nu[2,1]      6.08803987  6.08803987
    nu[3,1]      2.25041528  2.25041528
    nu[4,1]      3.06090809  3.06090809
    nu[5,1]      4.34053156  4.34053156
    nu[6,1]      2.18557190  2.18557190
    nu[7,1]      4.18590207  4.18590207
    nu[8,1]      5.52707641  5.52707641
    nu[9,1]      5.37412329  5.37412329

The first 24 rows are loading estimates under AIC selector (2nd column) and BIC selector (3rd column). Again, we observe that the two packages yield numerically the same loading estimates.

### Computation Time

Finally, we compare the computation time of **lslx** and **lsl**

``` r
fun_lslx <- function() {
  model <-
  '
  visual  :=> fix(1)* x1 + x2 + x3
  textual :=> fix(1)* x4 + x5 + x6
  speed   :=> fix(1)* x7 + x8 + x9
  visual  :~> x4 + x5 + x6 + x7 + x8 + x9
  textual :~> x1 + x2 + x3 + x7 + x8 + x9
  speed   :~> x1 + x2 + x3 + x4 + x5 + x6
  '
  r6_lslx <- lslx$new(model = model,
                      data = lavaan::HolzingerSwineford1939,
                      verbose = FALSE)
  r6_lslx$fit(penalty_method = "mcp",
              lambda_grid = seq(.01, .3, .01),
              delta_grid = 5,
              verbose = FALSE)
}

fun_lsl <- function() {
  lambda <- matrix(NA, 9, 3)
  lambda[c(1, 2, 3), 1] <- lambda[c(4, 5, 6), 2] <- lambda[c(7, 8, 9), 3] <- 1
  rc_sem <- lslSEM()
  rc_sem$input(raw = lavaan::HolzingerSwineford1939)
  rc_sem$specify(pattern = list(lambda = lambda))
  rc_sem$learn(penalty = list(type = "mcp", 
                              gamma = seq(.01, .3, .01), 
                              delta = 5), 
               variable = 7:15)
}

microbenchmark::microbenchmark(
  fun_lslx(),
  fun_lsl(),
  times = 1)
```

    Unit: milliseconds
           expr       min        lq      mean    median        uq       max neval
     fun_lslx()  115.7053  115.7053  115.7053  115.7053  115.7053  115.7053     1
      fun_lsl() 8475.4585 8475.4585 8475.4585 8475.4585 8475.4585 8475.4585     1

We can see that **lslx** is about 80 times faster than **lsl**. The improvement of **lslx** over **lsl** can be mainly credited to the hidden `C++` code written via **Rcpp** and **RcppEigen**.