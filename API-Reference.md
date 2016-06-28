> [Wiki](Home) ▸ **API Reference**

# Datalib API Reference

Below is the list of all top-level datalib functions and properties, grouped by category.

* [Data Import](#data-import)
* [Data Generators and Distributions](#data-generators-and-distributions)
* [Statistics](#statistics)
  * [Summary Statistics](#summary-statistics)
  * [Distance and Correlation Measures](#distance-and-correlation-measures)
  * [Modeling](#modeling)
  * [Entropy Measures](#entropy-measures)
  * [Binning, Histograms and Profiles](#binning-histograms-and-profiles)
* [Group-By Aggregation](#group-by-aggregation)
* [Utilities](#utilities)
  * [Type Checkers](#type-checkers)
  * [Type Conversion](#type-conversion)
  * [Object Helpers](#object-helpers)
  * [Object Properties](#object-properties)
  * [Sorting](#sorting)
  * [Strings](#strings)
  * [Miscellaneous](#miscellaneous)
* [String Formatting](#string-formatting)
  * [Templates](#templates)
  * [Format Values](#format-values)
  * [Auto-Format Values](#auto-format-values)
  * [Format Tables](#format-tables)
  * [Locales](#locales)

## [Data Import](Import)

* [dl.load](Import#dl_load) - Load data from a URL or file.
* [dl.load.headers](Import#dl_load_headers) - Custom request headers to include with all HTTP requests.
* [dl.load.useXHR](Import#dl_load_useXHR) - Flag indicating if XMLHttpRequest should be used to load files.
* [dl.load.sanitizeURL](Import#dl_load_sanitizeURL) - Checks URLs for validity prior to loading.
* [dl.read](Import#dl_read) - Parse loaded data according to format types.
* [dl.type](Import#dl_type) - Return first non-null type in an array of values.
* [dl.type.all](Import#dl_type_all) - Return first non-null types for fields of an input data table.
* [dl.type.infer](Import#dl_type_infer) - Perform type inference over an array of values.
* [dl.type.inferAll](Import#dl_type_inferAll) - Perform type inference over an input data table.
* [dl.json](Import#dl_json) - Load and parse JSON data.
* [dl.csv](Import#dl_csv) - Load and parse CSV (comma-separated values) data.
* [dl.tsv](Import#dl_tsv) - Load and parse TSV (tab-separated values) data.
* [dl.dsv](Import#dl_dsv) - Load and parse delimited text with a custom delimiter.
* [dl.topojson](Import#dl_topojson) - Load and parse TopoJSON data.
* [dl.treejson](Import#dl_treejson) - Load and parse JSON-format hierarchy data.

## [Data Generators and Distributions](Generators)
* [dl.zeros](Generators#dl_zeros) - Generate an array of zeros.
* [dl.repeat](Generators#dl_repeat) - Generate an array of a repeated value.
* [dl.range](Generators#dl_range) - Generate a range of numeric values.
* [dl.random.bootstrap](Generators#dl_random_bootstrap) - Generate bootstrapped samples.
* [dl.random.uniform](Generators#dl_random_uniform) - Model uniformly distributed numbers.
* [dl.random.integer](Generators#dl_random_integer) - Model uniformly distributed integers.
* [dl.random.normal](Generators#dl_random_normal) - Model normally (gaussian) distributed numbers.

## [Statistics](Statistics)

### [Summary Statistics](Statistics#SummaryStats)
* [dl.count](Statistics#dl_count) - Count the number of values.
* [dl.count.valid](Statistics#dl_count_valid) - Count the number of valid (non-null/undefined/NaN) values.
* [dl.count.missing](Statistics#dl_count_missing) - Count the number of null or undefined values.
* [dl.count.distinct](Statistics#dl_count_distinct) - Count the number of distinct values.
* [dl.count.map](Statistics#dl_count_map) - Construct a map of counts per distinct value.
* [dl.unique](Statistics#dl_unique) - Collect unique values.
* [dl.median](Statistics#dl_median) - Compute the median of an array of numbers.
* [dl.quartile](Statistics#dl_quartile) - Compute the quartile boundaries of an array of numbers.
* [dl.quantile](Statistics#dl_quantile) - Compute the quantile of a sorted array of numbers.
* [dl.sum](Statistics#dl_sum) - Compute the sum of an array of numbers.
* [dl.mean](Statistics#dl_mean) - Compute the mean (average) of an array of numbers.
* [dl.mean.geometric](Statistics#dl_mean_geometric) - Compute the geometric mean of an array of positive numbers.
* [dl.mean.harmonic](Statistics#dl_mean_harmonic) - Compute the harmonic mean of an array of numbers.
* [dl.variance](Statistics#dl_variance) - Compute the sample variance of an array of numbers.
* [dl.stdev](Statistics#dl_stdev) - Compute the sample standard deviation of an array of numbers.
* [dl.modeskew](Statistics#dl_modeskew) - Compute the Pearson mode skewness of an array of numbers.
* [dl.min](Statistics#dl_min) - Find the minimum value of an array of values.
* [dl.max](Statistics#dl_max) - Find the maximum value of an array of values.
* [dl.extent](Statistics#dl_extent) - Find the minimum and maximum of an array of values.
* [dl.extent.index](Statistics#dl_minIndex) - Find the integer indices of the minimum and maximum values.

### [Distance and Correlation Measures](Statistics#Distance)
* [dl.dot](Statistics#dl_dot) - Compute the dot product of two arrays of numbers.
* [dl.rank](Statistics#dl_rank) - Compute ascending rank scores for an array of values.
* [dl.cor](Statistics#dl_cor) - Compute the sample product-moment correlation of two arrays of numbers.
* [dl.cor.rank](Statistics#dl_cor_rank) - Compute the Spearman rank correlation of two arrays of values.
* [dl.cor.dist](Statistics#dl_cor_dist) - Compute the distance correlation of two arrays of numbers.
* [dl.dist](Statistics#dl_dist) - Compute the vector distance between two arrays of numbers.
* [dl.dist.mat](Statistics#dl_dist_mat) - Construct a mean-centered distance matrix for an array of numbers.
* [dl.covariance](Statistics#dl_covariance) - Compute the covariance between two arrays of numbers.
* [dl.cohensd](Statistics#dl_cohensd) - Compute Cohen's d effect size between two arrays of numbers.

### [Modeling](Statistics#Modeling)
* [dl.linearRegression](Statistics#dl_linearRegression) - Fit a univariate linear regression model.
* [dl.bootstrap.ci](Statistics#dl_bootstrap_ci) - Compute confidence intervals by bootstrapping.
* [dl.z.ci](Statistics#dl_z_ci) - Compute confidence intervals assuming a normal distribution.
* [dl.z.test](Statistics#dl_z_test) - Perform a z-test of means.

### [Entropy Measures](Statistics#Entropy)
* [dl.entropy](Statistics#dl_entropy) - Compute the Shannon entropy of an array of counts.
* [dl.mutual](Statistics#dl_mutual) - Compute mutual information and distance statistics.
* [dl.mutual.info](Statistics#dl_mutual_info) - Compute the mutual information between discrete variables.
* [dl.mutual.dist](Statistics#dl_mutual_dist) - Compute the information distance between discrete variables.

### [Binning, Histograms and Profiles](Statistics#Binning)
* [dl.bins](Statistics#dl_bins) - Determine quantitative bins (e.g., for a histogram).
* [dl.bins.date](Statistics#dl_bins_date) - Determine bins over common date/time units.
* [dl.$bin](Statistics#dl_$bin) - Create an accessor that maps values to binned values.
* [dl.histogram](Statistics#dl_histogram) - Compute a histogram for an array of values.
* [dl.profile](Statistics#dl_profile) - Compute a profile of summary statistics for a variable.
* [dl.summary](Statistics#dl_summary) - Compute profiles for all variables in a data set.

## [Group-By Aggregation](Group-By)
* [dl.groupby](Group-By#dl_groupby) - Create a group-by aggregation query.
* [groupby.stream](Group-By#stream) - Indicate if the aggregation should accept streaming removes.
* [groupby.key](Group-By#key) - Specify a key function for processing streaming removes.
* [groupby.summarize](Group-By#groupby_summarize) - Specify summary aggregates (min, max, median, _etc_.).
* [groupby.count](Group-By#groupby_count) - Specify a single count summary aggregate.
* [groupby.execute](Group-By#groupby_execute) - Aggregate an array of values and return the result.
* [groupby.insert](Group-By#groupby_insert) - Add an array of values to the aggregation.
* [groupby.remove](Group-By#groupby_remove) - Remove an array of values from the aggregation.
* [groupby.result](Group-By#groupby_result) - Return the current group-by aggregation result.
* [groupby.clear](Group-By#groupby_clear) - Clear all current results from the aggregation.

## [Utilities](Utilities)

### [Type Checkers](Utilities#TypeCheckers)
* [dl.isObject](Utilities#dl_isObject) - Check if a value is an Object.
* [dl.isFunction](Utilities#dl_isFunction) - Check if a value is a Function.
* [dl.isString](Utilities#dl_isString) - Check if a value is a String.
* [dl.isArray](Utilities#dl_isArray) - Check if a value is an Array.
* [dl.isNumber](Utilities#dl_isNumber) - Check if a value is a Number.
* [dl.isBoolean](Utilities#dl_isBoolean) - Check if a value is a Boolean.
* [dl.isDate](Utilities#dl_isDate) - Check if a value is a Date.
* [dl.isValid](Utilities#dl_isValid) - Check if a value is not null, undefined or NaN.
* [dl.isBuffer](Utilities#dl_isBuffer) - Check if a value is a Buffer.

### [Type Conversion](Utilities#TypeConversion)
* [dl.number](Utilities#dl_number) - Coerce a value to a number, ignoring nulls.
* [dl.boolean](Utilities#dl_boolean) - Coerce a value to a Boolean, ignoring nulls.
* [dl.date](Utilities#dl_date) - Coerce (parse) a value to a Date, ignoring nulls.
* [dl.array](Utilities#dl_array) - Wrap non-array values in a single-element array, ignoring nulls.
* [dl.str](Utilities#dl_str) - Coerce values to JSON-style strings with escaped quotes.

### [Object Helpers](Utilities#Objects)
* [dl.duplicate](Utilities#dl_duplicate) - Create a deep duplicate of an object.
* [dl.equal](Utilities#dl_equal) - Check if two objects are deeply equal.
* [dl.extend](Utilities#dl_extend) - Extend an object with the properties of another.
* [dl.keys](Utilities#dl_keys) - Extract an array of an Object's keys.
* [dl.vals](Utilities#dl_vals) - Extract an array of an Object's values.
* [dl.toMap](Utilities#dl_toMap) - Generate a boolean map Object from an array.

### [Object Properties](Utilities#Properties)
* [dl.field](Utilities#dl_field) - Parse a string property descriptor (e.g., "foo.bar") to an array.
* [dl.accessor](Utilities#dl_accessor) - Parse a string property descriptor to an accessor (getter) function.
* [dl.$](Utilities#dl_$) - A shorthand alias for [dl.accessor](Utilities#dl_accessor).
* [dl.mutator](Utilities#dl_mutator) - Parse a string property descriptor to a mutator (setter) function.
* [dl.$valid](Utilities#dl_$valid) - Create an accessor that indicates if an extracted value is valid.
* [dl.$length](Utilities#dl_$length) - Create an accessor that extracts the length of String or Array values.
* [dl.$in](Utilities#dl_$in) - Create an accessor that tests if an extracted value is contained in a set.
* [dl.$year](Utilities#dl_$year) - Create an accessor that extracts the year from Date values.
* [dl.$utcYear](Utilities#dl_$utcYear) - Create an accessor that extracts the UTC year from Date values.
* [dl.$month](Utilities#dl_$month) - Create an accessor that extracts the month from Date values.
* [dl.$utcMonth](Utilities#dl_$utcMonth) - Create an accessor that extracts the UTC month from Date values.
* [dl.$date](Utilities#dl_$date) - Create an accessor that extracts the day of the month from Date values.
* [dl.$utcDate](Utilities#dl_$utcDate) - Create an accessor that extracts the UTC day of the month from Date values.
* [dl.$day](Utilities#dl_$day) - Create an accessor that extracts the day of the week from Date values.
* [dl.$utcDay](Utilities#dl_$utcDay) - Create an accessor that extracts the UTC day of the week from Date values.
* [dl.$hour](Utilities#dl_$hour) - Create an accessor that extracts the hour from Date values.
* [dl.$utcHour](Utilities#dl_$utcHour) - Create an accessor that extracts the UTC hour from Date values.
* [dl.$minute](Utilities#dl_$minute) - Create an accessor that extracts the minute from Date values.
* [dl.$utcMinute](Utilities#dl_$utcMinute) - Create an accessor that extracts the UTC minute from Date values.

### [Sorting](Utilities#Sorting)
* [dl.comparator](Utilities#dl_comparator) - Generate a comparison function based on provided fields.
* [dl.cmp](Utilities#dl_cmp) - Default comparison function across data types.
* [dl.numcmp](Utilities#dl_numcp) - Default comparison function for numerical data.
* [dl.stablesort](Utilities#dl_stablesort) - Sorting method with guaranteed stable ordering.
* [dl.permute](Utilities#dl_permute) - Fisher-Yates permutation of an array.

### [Strings](Utilities#Strings)
* [dl.keystr](Utilities#dl_keystr) - Map an array of values to a string to use as a hash key.
* [dl.pad](Utilities#dl_pad) - Pads a string to a specified length.
* [dl.truncate](Utilities#dl_truncate) - Truncate a string value to limit its length.

### [Miscellaneous](Utilities#Misc)
* [dl.identity](Utilities#dl_identity) - Identity function that simply returns an input value.
* [dl.length](Utilities#dl_length) - Function that returns the length of a String or Array.
* [dl.true](Utilities#dl_true) - Function that simply returns true.
* [dl.false](Utilities#dl_false) - Function that simply returns false.

## [String Formatting](Formatting)

### [Templates](Formatting#Templates)
* [dl.template](Formatting#dl_template) - Generate a string template function for data objects.

### [Format Values](Formatting#Format_Values)
* [dl.format.number](Formatting#dl_format_number) - Format numerical values.
* [dl.format.numberPrefix](Formatting#dl_format_numberPrefix) - Format numerical values according to an [SI prefix](https://en.wikipedia.org/wiki/Metric_prefix#List_of_SI_prefixes).
* [dl.format.time](Formatting#dl_format_time) - Format datetime values in the local timezone.
* [dl.format.utc](Formatting#dl_format_utc) - Format datetime values in [Coordinated Universal Time (UTC)](https://en.wikipedia.org/wiki/Coordinated_Universal_Time).

### [Auto-Format Values](Formatting#Auto-Format_Values)
* [dl.format.auto.number](Formatting#dl_format_auto_number) - Automatically format numerical values.
* [dl.format.auto.linear](Formatting#dl_format_auto_linear) - Automatically format a linear range of numbers.
* [dl.format.auto.time](Formatting#dl_format_auto_time) - Automatically format local datetime values.
* [dl.format.auto.utc](Formatting#dl_format_auto_utc) - Automatically format [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) datetime values.

### [Format Tables](Formatting#Format_Tables)
* [dl.format.table](Formatting#dl_print_table) - Create a formatted print string for table data.
* [dl.format.summary](Formatting#dl_print_summary) - Create a formatted print string for table summary data.

### [Locales](Formatting#Locales)
* [dl.format.locale](Formatting#dl_format_locale) - Set the locale for number and datetime formatting.
* [dl.format.numberLocale](Formatting#dl_format_numberLocale) - Set the locale for number formatting.
* [dl.format.timeLocale](Formatting#dl_format_timeLocale) - Set the locale for datetime formatting.