The features of **lslx** are summarized as follows without references. For details of these features and references, please see the **lslx** package [document](https://cran.r-project.org/web/packages/lslx/lslx.pdf) 

## Modeling Capacity
* **lslx** adopts reticular action model (RAM) as model formulation.

* **lslx** uses an intuitive and flexible model syntax that is highly motivated by **lavaan**.

* **lslx** supports multi-group analysis.

* **lslx** can handle both continuous and ordinal data.

## Estimation Criterion
* **lslx** targets a maximum likelihood (ML) or least squares (LS) loss function with elastic-net or minimax concave penalty.

* **lslx** can flexibly set each coefficient as free, fixed, or penalized.

## Optimization Algorithm
* **lslx** minimizes the undifferentiable estimation criterion via a modified **glmnet** algorithm.

* **lslx** can efficiently solve the optimization problem by a core written by **Rcpp** and **RcppEigen**.

## Statistical Inference and Missing Data
* **lslx** can make robust inference based on sandwich standard error and mean-adjusted statistic.

* **lslx** can implement a robust two-step method with auxiliary variables for missing data.

* **lslx** can make valid post selection inferences.