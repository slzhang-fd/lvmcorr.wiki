This is an example of fitting pseudo data for the paper
> Zhang, S., Kuha, J., & Steele, F. (2023). [Modelling correlation matrices in multivariate data, with application to reciprocity and complementarity of child-parent exchanges of support.](https://arxiv.org/abs/2210.14751)

```
##############################################################
## Fit pseudo data for the paper:
## Modelling correlation matrices in multivariate data, 
## with application to reciprocity and complementarity 
## of child-parent exchanges of support
##############################################################


##############################################
## Install `lvmcorr` R package and its dependence
## for the first time running

required_packages <- c("Rcpp", "RcppArmadillo", "RcppProgress", "RcppDist")
new_packages <- required_packages[!(required_packages %in% installed.packages()[,"Package"])]
if(length(new_packages)) install.packages(new_packages)

if(!"lvmcorr" %in% installed.packages()) install.packages("Source/lvmcorr_0.1.1.tar.gz", type="source")


##############################################
## Load synthetic data

rm(list = ls())
# load("UKHLS9_synthetic.rda")
load("UKHLS9_real.rda")

##############################################
## Load lvmcorr package

library(lvmcorr)

##############################################
## Set models for mean and correlation matrix

mean_f <- formula(~ age40 + age40sq + female + distlong + partnerinhh + 
                   notemployed + highed + cylt2 + cy2to4 + cy5to10 + cy11to16 +
                   cygt16 + nsib_1 + nsib_2 + long_ill + ownhome + pmaxage70 + 
                   pmaxage70sq + paralone + ln_hh_income)

corr_f <- formula(~ age40 + age40sq + female + distlong + ln_hh_income)

##############################################
## It takes about 3 hrs for the following MCMC length settings
## A shorter length may be chosen to save some time

pseudo_data_res <- jcorr_model_simple(mean_f, corr_f, data = real_data, 
                                      mcmc_len = 10, verbose = T)

save(pseudo_data_res, file = "pseudo_res.rda")
```