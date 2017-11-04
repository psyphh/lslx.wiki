The features of **lslx** are summarized as follows without reference. For details of these features, please see the **lslx** package [document](https://cran.r-project.org/web/packages/lslx/lslx.pdf) 
## Modeling Capacity
**lslx** adopts reticular action model) as model formulation.

**lslx** uses an intuitive and flexible model syntax that is highly motivated by **lavaan**.

**lslx** supports multi-group analysis with additional feature that each model coefficient is decomposed into a reference component and increment component.

## Estimation Criterion
**lslx** implements a maximum likelihood (ML) loss function with lasso or minimax concave penalty.

**lslx** can flexibly set each coefficient as free, fixed, or penalized.

## Optimization Algorithm
**lslx** minimizes the undifferentiable estimation via a modified **glmnet** algorithm.

**lslx** can efficiently solve the optimization problem by a core written by **Rcpp** and **RcppEigen**.

## Statistical Inference and Missing Data
**lslx** can make robust inference based on sandwich standard error and mean-adjusted statistic.

**lslx** can implement a robust two-step method with auxiliary variables for missing data and make asymptotically valid inference under missing at random (MAR).