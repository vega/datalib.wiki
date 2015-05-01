> [Wiki](Home) ▸ [[API Reference]] ▸ **Statistics**

## Statistics

### Summary Statistics

<a name="dl_count" href="Statistics#dl_count">#</a>
dl.<b>count</b>(<i>values</i>[, <i>accessor</i>])

Count the number of non-null values. An optional _accessor_ function may be specified, which is equivalent to calling _values.map(accessor)_ before counting.

<a name="dl_count_distinct" href="Statistics#dl_count_distinct">#</a>
dl.count.<b>distinct</b>(<i>values</i>[, <i>accessor</i>])

Count the number of distinct values. Null and undefined values will be included as distinct values in the count. An optional _accessor_ function may be specified, which is equivalent to calling _values.map(accessor)_ before counting.

<a name="dl_count_nulls" href="Statistics#dl_count_nulls">#</a>
dl.count.<b>nulls</b>(<i>values</i>[, <i>accessor</i>])

Count the number of null or undefined values. An optional _accessor_ function may be specified, which is equivalent to calling _values.map(accessor)_ before counting.

<a name="dl_unique" href="Statistics#dl_unique">#</a>
dl.<b>unique</b>(<i>values</i>[, <i>accessor</i>])

Collect unique values and associated counts. Null and undefined values will be included among the unique values. An optional _accessor_ function may be specified, which is equivalent to calling _values.map(accessor)_ before tabulating unique values. The method returns an array of unique values. In addition the return array has a special property `counts`, a hash mapping values to occurrence counts.

```javascript
var u = dl.unique(['a', 'b', 'c', null, 'a', 'b']); // ['a', 'b', 'c', null]
u.counts; // {'a': 2, 'b': 2, 'c': 1, null: 1}
```

<a name="dl_median" href="Statistics#dl_median">#</a>
dl.<b>median</b>(<i>values</i>[, <i>accessor</i>])

Compute the median of an array of values, using the [R-7](http://en.wikipedia.org/wiki/Quantile#Quantiles_of_a_population) algorithm. If the array is empty, returns undefined. An optional *accessor* function may be specified, which is equivalent to calling *values.map(accessor)* before computing the median. This method ignores invalid values such as NaN and undefined; this is useful for computing the median of data while only considering the well-defined values.

<a name="dl_quantile" href="Statistics#dl_quantile">#</a>
dl.<b>quantile</b>(<i>numbers</i>, <i>p</i>)

Compute the quantile of a sorted array of numbers. Returns the *p*-quantile of the given sorted array of *numbers*, where *p* is a number in the range [0,1]. For example, the median can be computed using *p* = 0.5, the first quartile at *p* = 0.25, and the third quartile at *p* = 0.75. This particular implementation uses the [R-7](http://en.wikipedia.org/wiki/Quantile#Quantiles_of_a_population) algorithm, which is the default for the R programming language and Excel. This method requires that *numbers* contains numeric elements and is already sorted in ascending order.

```javascript
var a = [0, 1, 3];
dl.quantile(a, 0); // 0
dl.quantile(a, 0.5); // 1
dl.quantile(a, 1); // 3
dl.quantile(a, 0.25); // 0.5
dl.quantile(a, 0.75); // 2
dl.quantile(a, 0.1); // 0.19999999999999996 
```

<a name="dl_mean" href="Statistics#dl_mean">#</a>
dl.<b>mean</b>(<i>values</i>[, <i>accessor</i>])

Compute the mean (average) of an array of numbers. An optional *accessor* function may be specified, which is equivalent to calling *values.map(accessor)* before computing the mean. This method ignores invalid values such as NaN and undefined; this is useful for computing the mean of data while only considering the well-defined values.

<a name="dl_variance" href="Statistics#dl_variance">#</a>
dl.<b>variance</b>(<i>values</i>[, <i>accessor</i>])

Compute the sample variance of an array of numbers. Returns an [unbiased estimator of the population variance](http://mathworld.wolfram.com/SampleVariance.html) of the given *values* array of numbers. An optional *accessor* function may be specified, which is equivalent to calling *values.map(accessor)* before computing the variance. This method ignores invalid values such as NaN and undefined.

<a name="dl_stdev" href="Statistics#dl_stdev">#</a>
dl.<b>stdev</b>(<i>values</i>[, <i>accessor</i>])

Compute the sample standard deviation of an array of numbers. Returns the standard deviation, defined as the square root of the [bias-corrected variance](#dl_variance), of the given *values* array of numbers. If the array has fewer than two values, returns undefined. An optional *accessor* function may be specified, which is equivalent to calling *values.map(accessor)* before computing the standard deviation. This method ignores invalid values such as NaN and undefined.

<a name="dl_modeskew" href="Statistics#dl_modeskew">#</a>
dl.<b>modeskew</b>(<i>values</i>[, <i>accessor</i>])

Compute the Pearson mode skewness of an array of numbers. Returns the [mode skewness](http://en.wikipedia.org/wiki/Skewness#Pearson.27s_first_skewness_coefficient_.28mode_skewness.29), defined as *(mean - median) / stdev*. An optional *accessor* function may be specified, which is equivalent to calling *values.map(accessor)* before computing the mode skewness. This method ignores invalid values such as NaN and undefined.

<a name="dl_extent" href="Statistics#dl_extent">#</a>
dl.<b>extent</b>(<i>values</i>[, <i>accessor</i>])

Find the minimum and maximum of an array of values, using natural order. Returns an array of the form _[min, max]_. This method ignores invalid values such as NaN and undefined.

<a name="dl_extent_index" href="Statistics#dl_extent_index">#</a>
dl.extent.<b>index</b>(<i>values</i>[, <i>accessor</i>])

Find the integer indices of the minimum and maximum values, using natural order. Returns an array of the form _[min_index, max_index]_. This method ignores invalid values such as NaN and undefined.

<a name="dl_rank" href="Statistics#dl_rank">#</a>
dl.<b>rank</b>(<i>values</i>[, <i>accessor</i>])

Compute ascending rank scores for an array of values. The minimum value is a given a rank score of 1. Other values receive higher scores. In the case of ties, the average rank is assigned to all identical values.

```javascript
dl.rank([3,5,4]); // [1, 3, 2]
dl.rank([3, 4, 4, 5]); // [1, 2.5, 2.5, 4]
```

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