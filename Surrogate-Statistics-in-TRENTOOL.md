# Surrogate Statistics in TRENTOOL 

TRENTOOL computes the surrogate statistics as follows [(Lindner, 2011)](http://www.biomedcentral.com/1471-2202/12/119):

1. compute TE for each trial of original data (results in a vector `TE<sub>orig</sub>`)
2. create surrogate data by shuffling data between trials in the target time series -> this destroys any dependence between source and target while leaving the statistical properties of the data intact
3. compute TE for each trial of surrogate data (results in a vector `TE<sub>sur</sub>`)
4. calculate the mean difference between `TE<sub>orig</sub>` and `TE<sub>sur</sub>` (results in the statistic used, `diff<sub>orig</sub>`)
5. repeat n_permutations times:
     - randomly swap data between vectors `TE<sub>orig</sub>` and `TE<sub>sur</sub>`
     - compute the mean difference between the permuted vectors (results in a vector `diff<sub>perm</sub>`)
6. compare the distribution of differences obtained in (5) with the original difference obtained in (4)
-> if `diff<sub>orig</sub>` falls above the 97.5<sup>th</sup> or below the 2.5<sup>th</sup> percentile the TE value is considered significant with an alpha level of 0.05 % in a two-sided test