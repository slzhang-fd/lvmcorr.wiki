`lvmcorr` is an R package for estimating multivariate random-effect probit models using efficient Gibbs sampling procedures. 

The `lvmcorr` R package contains code associated with the article

> Zhang, S., Kuha, J., & Steele, F. (2023). [Modelling correlation matrices in multivariate data, with application to reciprocity and complementarity of child-parent exchanges of support.](https://arxiv.org/abs/2210.14751)

## Install the `lvmcorr ` package from GitHub
```
## install required packages
required_packages <- c("Rcpp", "RcppArmadillo", "RcppProgress", "RcppDist", "RcppTN", "coda")
new_packages <- required_packages[!(required_packages %in% installed.packages()[,"Package"])]
if(length(new_packages)) install.packages(new_packages)

remotes::install_github("slzhang-fd/lvmcorr")
```

## Usage 
Check an example in 
- [Demo: Fit synthetic data](https://github.com/slzhang-fd/lvmcorr/wiki/Fit-synthetic-data)
