> [Wiki](Home) ▸ [[API Reference]] ▸ **Statistics**

## Statistics

<a name="SummaryStats"></a>
### Summary Statistics

<a name="dl_count" href="Statistics#dl_count">#</a>
dl.<b>count</b>(<i>values</i>)

Count the number of values, including nulls. The return value is the same as the _values.length_ property.

<a name="dl_count_valid" href="Statistics#dl_count_valid">#</a>
dl.count.<b>valid</b>(<i>values</i>[, <i>accessor</i>])

Count the number of values that are not `null`, `undefined` or `NaN`. An optional _accessor_ function or property string may be specified, which is equivalent to calling _values.map(dl.$(accessor))_ before counting.

<a name="dl_count_missing" href="Statistics#dl_count_missing">#</a>
dl.count.<b>missing</b>(<i>values</i>[, <i>accessor</i>])

Count the number of `null` and `undefined` values. An optional _accessor_ function or property string may be specified, which is equivalent to calling _values.map(dl.$(accessor))_ before counting.

<a name="dl_count_distinct" href="Statistics#dl_count_distinct">#</a>
dl.count.<b>distinct</b>(<i>values</i>[, <i>accessor</i>])

Count the number of distinct values. This method treats `null`, `undefined` and `NaN` as three distinct values. An optional _accessor_ function or property string may be specified, which is equivalent to calling _values.map(dl.$(accessor))_ before counting.

<a name="dl_count_map" href="Statistics#dl_count_map">#</a>
dl.count.<b>map</b>(<i>values</i>[, <i>accessor</i>])

Construct a map of counts per distinct value. This method treats `null`, `undefined` and `NaN` as three distinct unique values. An optional _accessor_ function or property string may be specified, which is equivalent to calling _values.map(dl.$(accessor))_ before counting distinct values.

```javascript
dl.count.map(['a', 'b', 'c', null, 'a', 'b'])
// {'a': 2, 'b': 2, 'c': 1, 'null': 1}
```

<a name="dl_unique" href="Statistics#dl_unique">#</a>
dl.<b>unique</b>(<i>values</i>[, <i>accessor</i>])

Collect unique values. This method treats `null`, `undefined` and `NaN` as three distinct unique values. An optional _accessor_ function or property string may be specified, which is equivalent to calling _values.map(dl.$(accessor))_ before tabulating unique values. The method returns an array of unique values.

```javascript
dl.unique(['a', 'b', 'c', null, 'a', 'b']) // ['a', 'b', 'c', null]
```

<a name="dl_median" href="Statistics#dl_median">#</a>
dl.<b>median</b>(<i>values</i>[, <i>accessor</i>])

Compute the median of an array of values, using the [R-7](http://en.wikipedia.org/wiki/Quantile#Quantiles_of_a_population) algorithm. An optional _accessor_ function or property string may be specified, which is equivalent to calling _values.map(dl.$(accessor))_ before computing the median. This method ignores the invalid values `null`, `undefined` and `NaN`.

<a name="dl_quartile" href="Statistics#dl_quartile">#</a>
dl.<b>quartile</b>(<i>values</i>[, <i>accessor</i>])

Compute the quartile boundaries of an array of values, using the [R-7](http://en.wikipedia.org/wiki/Quantile#Quantiles_of_a_population) algorithm. Returns a three-element array of the form `[q1, q2, q3]`, where q1 is the lower quartile boundary, q2 is the median, q3 is the upper quartile boundary, and q3-q1 is the [interquartile range](http://en.wikipedia.org/wiki/Interquartile_range)). An optional _accessor_ function or property string may be specified, which is equivalent to calling _values.map(dl.$(accessor))_ before computing the quartiles. This method ignores the invalid values `null`, `undefined` and `NaN`.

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

<a name="dl_sum" href="Statistics#dl_sum">#</a>
dl.<b>sum</b>(<i>values</i>[, <i>accessor</i>])

Compute the sum of an array of numbers. An optional _accessor_ function or property string may be specified, which is equivalent to calling _values.map(dl.$(accessor))_ before computing the mean. This method ignores the invalid values `null`, `undefined` and `NaN`.

<a name="dl_mean" href="Statistics#dl_mean">#</a>
dl.<b>mean</b>(<i>values</i>[, <i>accessor</i>])

Compute the arithmetic mean (average) of an array of numbers. An optional _accessor_ function or property string may be specified, which is equivalent to calling _values.map(dl.$(accessor))_ before computing the mean. This method ignores the invalid values `null`, `undefined` and `NaN`.

<a name="dl_mean_geometric" href="Statistics#dl_mean_geometric">#</a>
dl.mean.<b>geometric</b>(<i>values</i>[, <i>accessor</i>])

Compute the [geometric mean](https://en.wikipedia.org/wiki/Geometric_mean) of an array of positive numbers. An optional _accessor_ function or property string may be specified, which is equivalent to calling _values.map(dl.$(accessor))_ before computing the mean. This method ignores the invalid values `null`, `undefined` and `NaN`. This method will throw an error if negative or zero values are observed.

<a name="dl_mean_harmonic" href="Statistics#dl_mean_harmonic">#</a>
dl.mean.<b>harmonic</b>(<i>values</i>[, <i>accessor</i>])

Compute the [harmonic mean](https://en.wikipedia.org/wiki/Harmonic_mean) of an array of numbers. An optional _accessor_ function or property string may be specified, which is equivalent to calling _values.map(dl.$(accessor))_ before computing the mean. This method ignores the invalid values `null`, `undefined` and `NaN`.

<a name="dl_variance" href="Statistics#dl_variance">#</a>
dl.<b>variance</b>(<i>values</i>[, <i>accessor</i>])

Compute the sample variance of an array of numbers. Returns an [unbiased estimator of the population variance](http://mathworld.wolfram.com/SampleVariance.html) of the given *values* array of numbers. An optional _accessor_ function or property string may be specified, which is equivalent to calling _values.map(dl.$(accessor))_ before computing the variance. This method ignores the invalid values `null`, `undefined` and `NaN`.

<a name="dl_stdev" href="Statistics#dl_stdev">#</a>
dl.<b>stdev</b>(<i>values</i>[, <i>accessor</i>])

Compute the sample standard deviation of an array of numbers. Returns the standard deviation, defined as the square root of the [bias-corrected variance](#dl_variance), of the given *values* array of numbers. If the array has fewer than two values, returns undefined. An optional _accessor_ function or property string may be specified, which is equivalent to calling _values.map(dl.$(accessor))_ before computing the standard deviation. This method ignores the invalid values `null`, `undefined` and `NaN`.

<a name="dl_modeskew" href="Statistics#dl_modeskew">#</a>
dl.<b>modeskew</b>(<i>values</i>[, <i>accessor</i>])

Compute the Pearson mode skewness of an array of numbers. Returns the [mode skewness](http://en.wikipedia.org/wiki/Skewness#Pearson.27s_first_skewness_coefficient_.28mode_skewness.29), defined as _(mean - median) / stdev_. An optional _accessor_ function or property string may be specified, which is equivalent to calling _values.map(dl.$(accessor))_ before computing the mode skewness. This method ignores the invalid values `null`, `undefined` and `NaN`.

<a name="dl_min" href="Statistics#dl_min">#</a>
dl.<b>min</b>(<i>values</i>[, <i>accessor</i>])

Find the minimum value of an array of values, using natural order. An optional _accessor_ function or property string may be specified, which is equivalent to calling _values.map(dl.$(accessor))_ before computing the minimum. This method ignores the invalid values `null`, `undefined` and `NaN`.

<a name="dl_max" href="Statistics#dl_max">#</a>
dl.<b>max</b>(<i>values</i>[, <i>accessor</i>])

Find the maximum value of an array of values, using natural order. An optional _accessor_ function or property string may be specified, which is equivalent to calling _values.map(dl.$(accessor))_ before computing the maximum. This method ignores the invalid values `null`, `undefined` and `NaN`.

<a name="dl_extent" href="Statistics#dl_extent">#</a>
dl.<b>extent</b>(<i>values</i>[, <i>accessor</i>])

Find the minimum and maximum of an array of values, using natural order. Returns an array of the form _[min, max]_. An optional _accessor_ function or property string may be specified, which is equivalent to calling _values.map(dl.$(accessor))_ before computing the extent. This method ignores the invalid values `null`, `undefined` and `NaN`.

<a name="dl_extent_index" href="Statistics#dl_extent_index">#</a>
dl.extent.<b>index</b>(<i>values</i>[, <i>accessor</i>])

Find the integer indices of the minimum and maximum values, using natural order. Returns an array of the form _[min_index, max_index]_. An optional _accessor_ function or property string may be specified, which is equivalent to calling _values.map(dl.$(accessor))_ before computing the extent. This method ignores the invalid values `null`, `undefined` and `NaN`.

<a name="dl_rank" href="Statistics#dl_rank">#</a>
dl.<b>rank</b>(<i>values</i>[, <i>accessor</i>])

Compute ascending rank scores for an array of values. The minimum value is a given a rank score of 1. Other values receive higher scores. In the case of ties, the average rank is assigned to all identical values. An optional _accessor_ function or property string may be specified, which is equivalent to calling _values.map(dl.$(accessor))_ before computing the rank scores. **Note:** the inclusion of `null`, `undefined` or `NaN` values may lead to unexpected results.

```javascript
dl.rank([3, 5, 4]); // [1, 3, 2]
dl.rank([3, 4, 4, 5]); // [1, 2.5, 2.5, 4]
```

<a name="dl_dist_mat" href="Statistics#dl_dist_mat">#</a>
dl.dist.<b>mat</b>(<i>numbers</i>)

Construct a mean-centered distance matrix for an array of numbers. The argument _numbers_ must be an array of valid numerical values. Returns a matrix of all pairwise 1D distances among a set of values, centered by subtracting global, row and column means. This method is primarily used as a subroutine for computing distance correlation ([dl.cor.dist](#dl_cor_dist)) measures.

<a name="Distance"></a>
### Distance and Correlation Measures

<a name="dl_dot" href="Statistics#dl_dot">#</a>
dl.<b>dot</b>(<i>x</i>, <i>y</i>) <br/>&nbsp;&nbsp;
dl.<b>dot</b>(<i>values</i>, <i>accessor_x</i>, <i>accessor_y</i>)

Compute the vector [dot product](http://en.wikipedia.org/wiki/Dot_product) of two arrays of numbers. The method accepts either two arrays of numbers (_x_ and _y_), or a _values_ array of objects and two corresponding accessors. This second option is equivalent to the first option after calling _values.map(dl.$(accessor))_ for each of the accessors.

<a name="dl_dist" href="Statistics#dl_dist">#</a>
dl.<b>dist</b>(<i>x</i>, <i>y</i>[, <i>exp</i>]) <br/>&nbsp;&nbsp;
dl.<b>dist</b>(<i>values</i>, <i>accessor_x</i>, <i>accessor_y</i>[, <i>exp</i>])

Compute the vector distance between two arrays of numbers. The method accepts either two arrays of numbers (_x_ and _y_), or a _values_ array of objects and two corresponding accessors. This second option is equivalent to the first option after calling _values.map(dl.$(accessor))_ for each of the accessors. The optional _exp_ argument provides an exponent for the distance calculation. The default is 2, corresponding to normal [Euclidean distance](http://en.wikipedia.org/wiki/Euclidean_distance).

<a name="dl_cor" href="Statistics#dl_cor">#</a>
dl.<b>cor</b>(<i>x</i>, <i>y</i>) <br/>&nbsp;&nbsp;
dl.<b>cor</b>(<i>values</i>, <i>accessor_x</i>, <i>accessor_y</i>)

Compute the [Pearson sample product-moment correlation](http://en.wikipedia.org/wiki/Pearson_product-moment_correlation_coefficient) of two arrays of numbers. The method accepts either two arrays of numbers (_x_ and _y_), or a _values_ array of objects and two corresponding accessors. This second option is equivalent to the first option after calling _values.map(dl.$(accessor))_ for each of the accessors.

<a name="dl_cor_rank" href="Statistics#dl_cor_rank">#</a>
dl.cor.<b>rank</b>(<i>x</i>, <i>y</i>) <br/>&nbsp;&nbsp;
dl.cor.<b>rank</b>(<i>values</i>, <i>accessor_x</i>, <i>accessor_y</i>)

Compute the [Spearman rank correlation](http://en.wikipedia.org/wiki/Spearman%27s_rank_correlation_coefficient) of two arrays of values. The method accepts either two arrays of numbers (_x_ and _y_), or a _values_ array of objects and two corresponding accessors. This second option is equivalent to the first option after calling _values.map(dl.$(accessor))_ for each of the accessors. Ranks are computed using [dl.rank](#dl_rank).

<a name="dl_cor_dist" href="Statistics#dl_cor_dist">#</a>
dl.cor.<b>dist</b>(<i>x</i>, <i>y</i>) <br/>&nbsp;&nbsp;
dl.cor.<b>dist</b>(<i>values</i>, <i>accessor_x</i>, <i>accessor_y</i>)

Compute the [distance correlation](http://en.wikipedia.org/wiki/Distance_correlation) of two arrays of numbers. The method accepts either two arrays of numbers (_x_ and _y_), or a _values_ array of objects and two corresponding accessors. This second option is equivalent to the first option after calling _values.map(dl.$(accessor))_ for each of the accessors.

<a name="dl_covariance" href="Statistics#dl_covariance">#</a>
dl.<b>covariance</b>(<i>x</i>, <i>y</i>) <br/>&nbsp;&nbsp;
dl.<b>covariance</b>(<i>values</i>, <i>accessor_x</i>, <i>accessor_y</i>)

Computes the [covariance](https://en.wikipedia.org/wiki/Covariance) between two arrays of numbers. The method accepts either two arrays of numbers (_x_ and _y_), or a _values_ array of objects and two corresponding accessors. This second option is equivalent to the first option after calling _values.map(dl.$(accessor))_ for each of the accessors. This method will ignore non-valid values so long as they are paired across input vectors.

<a name="dl_cohensd" href="Statistics#dl_cohensd">#</a>
dl.<b>cohensd</b>(<i>x</i>, <i>y</i>) <br/>&nbsp;&nbsp;
dl.<b>cohensd</b>(<i>values</i>, <i>accessor_x</i>, <i>accessor_y</i>)

Computes the [Cohen's _d_ effect size](https://en.wikipedia.org/wiki/Effect_size#Cohen.27s_d) between two arrays of numbers. Cohen's _d_ is defined as the difference between two means divided by a standard deviation for the data. The method accepts either two arrays of numbers (_x_ and _y_), or a _values_ array of objects and two corresponding accessors. This second option is equivalent to the first option after calling _values.map(dl.$(accessor))_ for each of the accessors. This method will ignore non-valid values so long as they are paired across input vectors.

<a name="Modeling"></a>
### Modeling

Datalib provides basic methods for linear regression as well as confidence intervals and significance tests for normally-distributed data. For utilities for probability distributions, see the [Data Generators and Distributions](Generators) documentation.

<a name="dl_linearRegression" href="Statistics#dl_linearRegression">#</a>
dl.<b>linearRegression</b>(<i>x</i>, <i>y</i>) <br/>&nbsp;&nbsp;
dl.<b>linearRegression</b>(<i>values</i>, <i>accessor_x</i>, <i>accessor_y</i>)

Fit a univariate [linear regression](https://en.wikipedia.org/wiki/Linear_regression) model, regressing _y_ against the predictor _x_. The method accepts either two arrays of numbers (_x_ and _y_), or a _values_ array of objects and two corresponding accessors. This second option is equivalent to the first option after calling _values.map(dl.$(accessor))_ for each of the accessors. This method will ignore non-valid values so long as they are paired across input vectors. Returns a "fit" object with the properties _slope_, _intercept_, _rss_ (the sum-squared residual error), and _R_ (the square root of the [coefficient of determination](https://en.wikipedia.org/wiki/Coefficient_of_determination), equal to Pearson's correlation coefficient).

<a name="dl_bootstrap_ci" href="Statistics#dl_bootstrap_ci">#</a>
dl.bootstrap.<b>ci</b>(<i>values</i>[, <i>runs</i>, <i>alpha</i>, <i>smooth</i>]) <br/>&nbsp;&nbsp;
dl.bootstrap.<b>ci</b>(<i>values</i>, <i>accessor</i>[, <i>runs</i>, <i>alpha</i>, <i>smooth</i>])

Compute confidence intervals based on a bootstrap sample of the provided numerical _values_. Returns an array of the form _[min_extent, max_extent]_. An optional _accessor_ function or property string may be specified, which is equivalent to calling _values.map(dl.$(accessor))_ before computing the extent. This method ignores the invalid values `null`, `undefined` and `NaN`. The _runs_ parameter indicates the number of bootstrapping runs to perform (default 1000). The _alpha_ parameter defaults to 0.05, indicating 95% confidence intervals. The _smooth_ parameter determines how much noise to add to each sampled value (see [dl.random.bootstrap](Generators#dl_random_bootstrap)).

<a name="dl_z_ci" href="Statistics#dl_z_ci">#</a>
dl.z.<b>ci</b>(<i>values</i>[, <i>alpha</i>]) <br/>&nbsp;&nbsp;
dl.z.<b>ci</b>(<i>values</i>, <i>accessor</i>[, <i>alpha</i>])

Compute confidence intervals assuming a normal (gaussian) distribution using the specified _alpha_ level. Returns an array of the form _[min_extent, max_extent]_. An optional _accessor_ function or property string may be specified, which is equivalent to calling _values.map(dl.$(accessor))_ before computing the extent. This method ignores the invalid values `null`, `undefined` and `NaN`. The _alpha_ parameter defaults to 0.05, indicating 95% confidence intervals.

<a name="dl_z_test" href="Statistics#dl_z_test">#</a>
dl.z.<b>test</b>(<i>values</i>[, <i>accessor</i>, <i>options</i>]) <br/>&nbsp;&nbsp;
dl.z.<b>test</b>(<i>x</i>, <i>y</i>[, <i>options</i>]) <br/>&nbsp;&nbsp;
dl.z.<b>test</b>(<i>values</i>, <i>accessor_x</i>, <i>accessor_y</i>[, <i>options</i>])

Perform a [z-test](http://en.wikipedia.org/wiki/Z-test) of means. Returns the p-value of the test. If a single array (with optional _accessor_) is provided, performs a one-sample location test. If two arrays or a table and two accessors are provided, performs a two-sample location test. A paired test is performed if specified by the options hash. This method ignores the invalid values `null`, `undefined` and `NaN`.

The supported _options_ properties are:
- _paired_: A boolean flag indicating if a two-sample test is being conducted on paired samples.
- _nullh_: A number indicating the null hypothesis for the difference between means (default 0).

<a name="Entropy"></a>
### Entropy Measures

<a name="dl_entropy" href="Statistics#dl_entropy">#</a>
dl.<b>entropy</b>(<i>counts</i>[, <i>accessor</i>])

Compute the [Shannon entropy](http://en.wikipedia.org/wiki/Entropy_%28information_theory%29) of an array of counts. An optional _accessor_ function or property string may be specified, which is equivalent to calling _counts.map(dl$(accessor))_ before computing the entropy. If _counts_ is empty or contains zero values only, this method returns zero.

<a name="dl_mutual" href="Statistics#dl_mutual">#</a>
dl.<b>mutual</b>(<i>x</i>, <i>y</i>, <i>counts</i>) <br/>&nbsp;&nbsp;
dl.<b>mutual</b>(<i>values</i>, <i>accessor_x</i>, <i>accessor_y</i>, <i>accessor_counts</i>)

Computes both the [mutual information](http://en.wikipedia.org/wiki/Mutual_information) and mutual information distance between two discrete variables. Returns an array of the form _[I, 1-I/H]_, where _I_ is the mutual information and _H_ is the joint entropy of _x_ and _y_. This method accepts either three arrays of numbers or an array of values objects and three corresponding accessors. This second option is equivalent to the first option after calling _values.map(dl.$(accessor))_ for each of the accessors. The _x_ and _y_ values represent discrete random variables for which to compute the mutual information. For each index _i_, the corresponding _x_ and _y_ values must denote a **unique** bin in the two-dimensional joint frequency distribution. For each of these bins, the _counts_ value indicates the occurrence frequency.

<a name="dl_mutual_info" href="Statistics#dl_mutual_info">#</a>
dl.mutual.<b>info</b>(<i>x</i>, <i>y</i>, <i>counts</i>) <br/>&nbsp;&nbsp;
dl.mutual.<b>info</b>(<i>values</i>, <i>accessor_x</i>, <i>accessor_y</i>, <i>accessor_counts</i>)

Computes the [mutual information](http://en.wikipedia.org/wiki/Mutual_information) between two discrete variables. The return value is the first element in the array returned by [dl.mutual](#dl_mutual). This method accepts either three arrays of numbers or an array of values objects and three corresponding accessors. This second option is equivalent to the first option after calling _values.map(dl.$(accessor))_ for each of the accessors. The _x_ and _y_ values represent discrete random variables for which to compute the mutual information. For each index _i_, the corresponding _x_ and _y_ values must denote a **unique** bin in the two-dimensional joint frequency distribution. For each of these bins, the _counts_ value indicates the occurrence frequency.

<a name="dl_mutual_dist" href="Statistics#dl_mutual_dist">#</a>
dl.mutual.<b>dist</b>(<i>x</i>, <i>y</i>, <i>counts</i>) <br/>&nbsp;&nbsp;
dl.mutual.<b>dist</b>(<i>values</i>, <i>accessor_x</i>, <i>accessor_y</i>, <i>accessor_counts</i>)

Computes the [mutual information distance](http://en.wikipedia.org/wiki/Mutual_information#Metric) between two discrete variables. The return value is the second element in the array returned by [dl.mutual](#dl_mutual). This method accepts either three arrays of numbers or an array of values objects and three corresponding accessors. This second option is equivalent to the first option after calling _values.map(dl.$(accessor))_ for each of the accessors. The _x_ and _y_ values represent discrete random variables for which to compute the mutual information. For each index _i_, the corresponding _x_ and _y_ values must denote a **unique** bin in the two-dimensional joint frequency distribution. For each of these bins, the _counts_ value indicates the occurrence frequency.

<a name="Binning"></a>
### Binning, Histograms and Profiles

<a name="dl_bins" href="Statistics#dl_bins">#</a>
dl.<b>bins</b>(<i>options</i>)

Determine quantitative bins (e.g., for a histogram). Based on the parameters given, this method will search over a space of possible bins, aligning step sizes with a given number base and applying constraints such as the maximum number of allowable bins. Given a set of options (see below), returns an object describing the binning scheme, including `start`, `stop` and `step` properties.

The supported options properties are:
- _min_: (required) The minimum bin value to consider.
- _max_: (required) The maximum bin value to consider.
- _base_: The number base to use for automatic bin determination (default is base 10).
- _maxbins_: The maximum number of allowable bins.
- _step_: An exact step size to use between bins. If provided, options such as _maxbins_ will be ignored.
- _steps_: An array of allowable step sizes to choose from.
- _minstep_: A minimum allowable step size (particularly useful for integer values).
- _div_: An array of scale factors indicating allowable subdivisions. The default value is [5, 2], which indicates that for base 10 numbers (the default base), the method may consider dividing bin sizes by 5 and/or 2. For example, for an initial step size of 10, the method can check if bin sizes of 2 (= 10/5), 5 (= 10/2), or 1 (= 10/(5*2)) might also satisfy the given constraints.

In addition, the returned bin descriptor includes two bound methods:
- _value_: given an input value, will return the corresponding bin value
- _index_: given an input value, will return the integer bin index

```javascript
dl.bins({min:0, max:1, maxbins:10}); // {start:0, stop:1, step:0.1}
dl.bins({min:0, max:10, maxbins:5}); // {start:0, stop:10, step:2}
```

```javascript
var b = dl.bins({min:5, max:10, maxbins:5}); // {start:5, stop:10, step:1}

b.index(5);   // 0
b.index(6);   // 1
b.index(7.2); // 2

b.value(5);   // 5
b.value(6.5); // 6
b.value(8.7); // 8
```

<a name="dl_bins_date" href="Statistics#dl_bins_date">#</a>
dl.bins.<b>date</b>(<i>options</i>)

Determine bins over common date/time units, appropriate for both Date objects or UNIX timestamp values. Based on the span of the provided _min_ and _max_ options, this method first determines an appropriate time unit (years, months, days, etc) and then uses [dl.bin](#dl_bin) to produce a binning scheme. To ensure consistent processing, this method performs all date calculations using UTC time.

Options in addition to those supported by [dl.bin](#dl_bin) are:
- _minbins_: The minimum number of allowable bins (default 4).
- _utc_: A boolean indicating if time binning should be performed on [Coordinated Universal Time (UTC)](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) Date values. The default value is `false`, in which case the local timezone is used instead.
- _unit_: A string value indicating an explicit date/time unit to use for binning. If specified, no automatic search for an appropriate time unit will be performed. Valid values are the chronological units `'year'`, `'month'`, `'day'`, `'hour'`, `'minute'`, or `'second'` and the pluralized periodic units `'months'` (month of year), `'dates'` (day of month), `'weekdays'`, `'hours'` (hour of day), `'minutes'` (minute of hour), or `'seconds'` (second of minute).

```javascript
var b = dl.bins.date({
  min: Date.parse('1/1/2000'),
  max: Date.parse('1/1/2010')
}); // {start: 2000, stop: 2010, step: 1} -> numerical year codes

b.index(Date.parse('1/1/2000')); // 0
b.index(Date.parse('1/1/2010')); // 10

b.value(b.start).toUTCString();  // "Sat, 01 Jan 2000 00:00:00 GMT"
b.value(b.stop).toUTCString();   // "Fri, 01 Jan 2010 00:00:00 GMT"
```

```javascript
var b = dl.bins.date({
  min:  Date.parse('1/1/2000'),
  max:  Date.parse('1/1/2001'),
  unit: 'month'
}); // {start: 24000, stop: 24012, step: 1} -> numerical month codes

b.index(Date.parse('1/1/2000')); // 0
b.index(Date.parse('1/1/2001')); // 12

b.value(b.start).toUTCString();  // "Sat, 01 Jan 2000 00:00:00 GMT"
b.value(b.stop).toUTCString();   // "Mon, 01 Jan 2001 00:00:00 GMT"
```

<a name="dl_$bin" href="Statistics#dl_$bin">#</a>
dl.<b>$bin</b>([<i>values</i>, <i>accessor</i>, <i>options</i>])

Create a function that maps values to binned values. The method optionally accepts an array of _values_, an _accessor_, and/or an _options_ hash for [dl.bins](#dl_bins). Any combination of input arguments is legal so long as they are provided in the specified order. If the _values_ array is provided, it will be used to configure the minimum and maximum bin values. If provided, the _accessor_ will be used to retrieve a value prior to binning.

The _options_ parameter may include a _type_ property to inform the type of bins; for example, `'date'` will cause [dl.bins.date](#dl_bins_date) to be used to determine the binning scheme, `'string'` will result in no additional binning. If the _type_ property is not specified, this method will attempt to guess the type by calling `dl.type(values, f)`. For more, see the discussion of the _type_ property under [dl.histogram](#dl_histogram).

```javascript
var values = [1, 2.5, 6.4, 9.2];
var b = dl.$bin(values);
b(1.0); // 1
b(3.7); // 3
```

```javascript
var values = [{v:1}, {v:2.5}, {v:6.4}, {v:9.2}];
var b = dl.$bin(values, 'v');
b({v:1.0}); // 1
b({v:3.7}); // 3
```

<a name="dl_histogram" href="Statistics#dl_histogram">#</a>
dl.<b>histogram</b>(<i>values</i>[, <i>options</i>]) <br/>&nbsp;&nbsp;
dl.<b>histogram</b>(<i>values</i>, <i>accessor<i>[, <i>options</i>])

Compute a histogram for an array of values. Given an input _values_ array, an optional _accessor_ function and optional _options_ hash, returns a histogram of per-value counts. Numerical and date values are binned (using [dl.bins](#dl_bins) or [dl.bins.date](#dl_bins_date)) prior to counting. The return value is an array of objects of the form `{value: v, count: c}`, where `v` is the (binned) value and `c` is the number of observed values in that bin.

The options hash may include any of the parameters accepted by [dl.bins](#dl_bins) or [dl.bins.date](#dl_bins_date). If _min_ and _max_ options are not provided, they will be determined using [dl.extent](#dl_extent). The histogram method also accepts the following additional options:
- _type_: The data type to use for binning. The valid values are `'string'`, `'number'`, `'integer'` or `'date'`. By default, the histogram method will attempt to automatically determine the type based on the first non-null value found in the _values_ array. For string-type data, the histogram contains counts of all distinct values using [dl.unique](#dl_unique). For number-typed data, [dl.bins](#dl_bins) is used to determine the binning scheme. Integer-typed data is treated similarry, but with a _minstep_ of 1 imposed. Date-typed data is binned using [dl.bins.date](#dl_bins_date).
- _sort_: For string-typed data only, the histogram will be sorted by count when true. Otherwise, the histogram will be use the natural order of the values.

<a name="dl_profile" href="Statistics#dl_profile">#</a>
dl.<b>profile</b>(<i>values</i>[, <i>accessor</i>])

Compute a profile of summary statistics for a variable. An optional _accessor_ function may be specified, which is equivalent to calling _values.map(accessor)_ prior to profile calculation. The returned object contains a collection of computed statistics (see example below).

```javascript
var x = dl.random.normal().samples(1000);
var p = dl.profile(x);
/*
{
  "unique": {...},      // hash of all value:count pairs
  "count": 1000,
  "valid": 1000,
  "missing": 0,
  "distinct": 1000,
  "min": -2.7983914656538427,
  "max": 2.9931226872439436,
  "mean": 0.024987537472992594,
  "stdev": 0.965105294571081,
  "median": 0.012544328964464974,
  "q1": -0.6686040453830552, // 25th percentile
  "q3": 0.7090708668163043   // 75th percentile
  "modeskew": 0.01289310977623195,
}
*/
```

<a name="dl_summary" href="Statistics#dl_summary">#</a>
dl.<b>summary</b>(<i>data</i>[, <i>fields</i>])

Compute profiles for all variables in a data set. An optional _fields_ array provides a list of variable names for which to compute summaries. If _fields_ is unspecified, than all keys found on the first object in the input _data_ array will be used as the variables. The summary method then invokes [dl.profile](#dl_profile) for each variable and returns an array of the computed profiles. To generate a string representation of a summary, use [dl.print.summary](Printing#dl_print_summary).

```javascript
var data = [...];                // an array of data objects
var summary = dl.summary(data);  // summarize all variables
console.log(summary.toString()); // print summary statistics to the console
/*
[
{
  "field": ...,         // field name
  "unique": {...},      // hash of all value:count pairs
  "count": 1000,
  "valid": 1000,
  "missing": 0,
  "distinct": 1000,
  "min": -2.7983914656538427,
  "max": 2.9931226872439436,
  "mean": 0.024987537472992594,
  "stdev": 0.965105294571081,
  "median": 0.012544328964464974,
  "q1": -0.6686040453830552, // 25th percentile
  "q3": 0.7090708668163043   // 75th percentile
  "modeskew": 0.01289310977623195,
},
...
]
*/
```