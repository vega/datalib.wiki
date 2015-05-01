> [Wiki](Home) ▸ [[API Reference]] ▸ **Statistics**

## Statistics

### Summary Statistics

<a name="dl_count" href="Statistics#dl_count">#</a>
dl.<b>count</b>(<i>values</i>[, <i>accessor</i>])

Count the number of non-null values.

<a name="dl_count_distinct" href="Statistics#dl_count_distinct">#</a>
dl.count.<b>distinct</b>(<i>values</i>[, <i>accessor</i>])

Count the number of distinct values.

<a name="dl_count_nulls" href="Statistics#dl_count_nulls">#</a>
dl.count.<b>nulls</b>(<i>values</i>[, <i>accessor</i>])

Count the number of null or undefined values.

<a name="dl_unique" href="Statistics#dl_unique">#</a>
dl.<b>unique</b>(<i>values</i>[, <i>accessor</i>])

Collect unique values and associated counts.

<a name="dl_median" href="Statistics#dl_median">#</a>
dl.<b>median</b>(<i>values</i>[, <i>accessor</i>])

Compute the median of an array of values.

<a name="dl_quantile" href="Statistics#dl_quantile">#</a>
dl.<b>quantile</b>(<i>values</i>, <i>p</i>)

Compute the quantile of a sorted array of numbers.

<a name="dl_mean" href="Statistics#dl_mean">#</a>
dl.<b>mean</b>(<i>values</i>[, <i>accessor</i>])

Compute the mean (average) of an array of numbers.

<a name="dl_variance" href="Statistics#dl_variance">#</a>
dl.<b>variance</b>(<i>values</i>[, <i>accessor</i>])

Compute the sample variance of an array of numbers.

<a name="dl_stdev" href="Statistics#dl_stdev">#</a>
dl.<b>stdev</b>(<i>values</i>[, <i>accessor</i>])

Compute the sample standard deviation of an array of numbers.

<a name="dl_modeskew" href="Statistics#dl_modeskew">#</a>
dl.<b>modeskew</b>(<i>values</i>[, <i>accessor</i>])

Compute the Pearson mode skewness of an array of numbers.

<a name="dl_extent" href="Statistics#dl_extent">#</a>
dl.<b>extent</b>(<i>values</i>[, <i>accessor</i>])

Find the minimum and maximum of an array of values.

<a name="dl_extent_index" href="Statistics#dl_extent_index">#</a>
dl.extent.<b>index</b>(<i>values</i>[, <i>accessor</i>])

Find the integer indices of the minimum and maximum values.

<a name="dl_rank" href="Statistics#dl_rank">#</a>
dl.<b>rank</b>(<i>values</i>[, <i>accessor</i>])

Compute ascending rank scores for an array of values.

<a name="dl_dist_mat" href="Statistics#dl_dist_mat">#</a>
dl.dist.<b>mat</b>(<i>values</i>)

Construct a mean-centered distance matrix for an array of numbers.


### Distance and Correlation Measures

<a name="dl_dot" href="Statistics#dl_dot">#</a>
dl.<b>dot</b>(<i>x</i>, <i>y</i>)

Compute the dot product of two arrays of numbers.

<a name="dl_dist" href="Statistics#dl_dist">#</a>
dl.<b>dist</b>(<i>x</i>, <i>y</i>[, <i>exp</i>])

Compute the vector distance between two arrays of numbers.

<a name="dl_cor" href="Statistics#dl_cor">#</a>
dl.<b>cor</b>(<i>x</i>, <i>y</i>)

Compute the sample product-moment correlation of two arrays of numbers.

<a name="dl_cor_rank" href="Statistics#dl_cor_rank">#</a>
dl.cor.<b>rank</b>(<i>x</i>, <i>y</i>)

Compute the Spearman rank correlation of two arrays of values.

<a name="dl_cor_dist" href="Statistics#dl_cor_dist">#</a>
dl.cor.<b>dist</b>(<i>x</i>, <i>y</i>)

Compute the distance correlation of two arrays of numbers.


### Entropy Measures

<a name="dl_entropy" href="Statistics#dl_entropy">#</a>
dl.<b>entropy</b>(<i>counts</i>, <i>accessor</i>)

Compute the Shannon entropy of an array of counts.

<a name="dl_entropy_normalized" href="Statistics#dl_entropy_normalized">#</a>
dl.entropy.<b>normalized</b>(<i>counts</i>, <i>accessor</i>)

Compute normalized Shannon entropy of an array of counts.

<a name="dl_entropy_mutual" href="Statistics#dl_entropy_mutual">#</a>
dl.entropy.<b>mutual</b>(<i>x</i>, <i>y</i>, <i>counts</i>)

Compute the mutual information between two discrete variables.


### Binning, Histograms and Profiles

<a name="dl_bin" href="Statistics#dl_bin">#</a>
dl.<b>bin</b>(<i>options</i>)

Determine quantitative bins (e.g., for a histogram).

<a name="dl_bin_date" href="Statistics#dl_bin_date">#</a>
dl.bin.<b>date</b>(<i>options</i>)

Determine bins over common date/time units.

<a name="dl_histogram" href="Statistics#dl_histogram">#</a>
dl.<b>histogram</b>(<i>values</i>[, <i>options</i>])

Compute a histogram for an array of values.

<a name="dl_profile" href="Statistics#dl_profile">#</a>
dl.<b>profile</b>(<i>values</i>, <i>accessor</i>)

Compute a profile of summary statistics for a variable.

<a name="dl_summary" href="Statistics#dl_summary">#</a>
dl.<b>summary</b>(<i>data</i>[, <i>fields</i>])

Compute profiles for all variables in a data set.