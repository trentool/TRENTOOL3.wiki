### Surrogate statistics for trial data (not using the ensemble method for TE estimation)

TRENTOOL computes the surrogate statistics as follows [(Lindner, 2011)](http://www.biomedcentral.com/1471-2202/12/119):

1. compute TE for each trial of original data (results in a vector `TE_orig`)
2. create surrogate data by shuffling data between trials in the target time series -> this destroys any dependence between source and target while leaving the statistical properties of the data intact
3. compute TE for each trial of surrogate data (results in a vector `TE_sur`)
4. calculate the mean difference between `TE_orig` and `TE_sur` (results in the statistic used, `diff_orig`)
5. repeat the following `cfgTEP.n_permutations` times (results in a vector `diff_perm`):
     - randomly swap data between vectors `TE_orig` and `TE_sur`
     - compute the mean difference between the permuted vectors
6. compare the distribution of differences obtained in (5) with the original difference obtained in (4)
-> if `diff_orig` falls above the 97.5<sup>th</sup> or below the 2.5<sup>th</sup> percentile the TE value is considered significant with an alpha level of 0.05 % in a two-sided test

***
Go back to the [FAQ page](https://github.com/trentool/TRENTOOL3/wiki/FAQ).
***

### Surrogate statistics for TE values estimated using the ensemble method

When using the ensemble method ([Gomez-Herrero, 2010](http://arxiv.org/abs/1008.0539)) for TE estimation, surrogate statistics are computed as follows :

1. compute TE for original data by pooling over all trials (results in a _scalar value_ `TE_orig`)
2. repeat the following `cfgTEP.n_permutations` times (results in a vector `TE_sur`):
     - create surrogate data by shuffling data between trials in the target time series -> this destroys any dependence between source and target while leaving the statistical properties of the data intact
     - compute TE for surrogate data by pooling over all trials
3. compare the distribution of TE values obtained in (2) with the original difference obtained in (1)
-> if `diff_orig` falls above the 95<sup>th</sup> percentile the TE value is considered significant with an alpha level of 0.05 % in a one-sided test

Note that this method is computationally more heavy, because the short cut used for trial data does not work if TE is estimated by pooling over trials (this results in a single TE value, so TE values can no longer be swapped between trials). To obtain a test distribution, TE has to be estimated for each created surrogate data set. This makes the ensemble method for TE estimation computationally very demanding and requires the use of a GPU for TE estimation (TE is estimated in parallel for original data and surrogate data on the GPU).

***
Go back to the [FAQ page](https://github.com/trentool/TRENTOOL3/wiki/FAQ).