> [Wiki](Home) ▸ **API Reference**

# Datalib API Reference

Below is the list of all top-level datalib functions and properties, grouped by category.

See one of:
* [Data Import](#data-import)
* [Data Generators](#data-generators)
* [Statistics](#statistics)
* [Utilities](#utilities)
  * [Type Checkers](#type-checkers)
  * [Type Conversion](#type-conversion)
  * [Object Helpers](#object-helpers)
  * [Object Properties](#object-properties)
  * [Sorting](#sorting)
  * [Strings](#strings)
  * [Miscellaneous](#miscellaneous)


## [Data Import](Import)

* [dl.load](Import#dl_load) - Load data from a URL or file.
* [dl.read](Import#dl_read) - Parse loaded data according to format types.
* [dl.read.type](Import#dl_read_type) - Perform type inference over an array of values.
* [dl.read.types](Import#dl_read_types) - Perform type inference over an input data table.
* [dl.json](Import#dl_json) - Load and parse JSON data.
* [dl.csv](Import#dl_csv) - Load and parse csv (comma-separated values) data.
* [dl.tsv](Import#dl_tsv) - Load and parse tsv (tab-separated values) data.
* [dl.topojson](Import#dl_topojson) - Load and parse TopoJSON data.
* [dl.treejson](Import#dl_treejson) - Load and parse JSON-format hierarchy data.

## [Data Generators](Generators)
* [dl.zeros](Generators#dl_zeros) - Generate an array of zeros.
* [dl.repeat](Generators#dl_repeat) - Generate an array of a repeated value.
* [dl.range](Generators#dl_range) - Generate a range of numeric values.
* [dl.random.uniform](Generators#dl_random_uniform) - Sample numbers from a uniform distribution.
* [dl.random.integer](Generators#dl_random_integer) - Sample integers from a uniform distribution.
* [dl.random.normal](Generators#dl_random_normal) - Sample numbers from a normal distribution.

## [Statistics](Statistics)
* [dl.bin](Statistics#dl_bin) - Determine quantitative bins (e.g., for a histogram).
* [dl.bin.date](Statistics#dl_bin_date) - Determine bins over common date/time units.
* [dl.count](Statistics#dl_count) - Count the number of non-null values.
* [dl.count.distinct](Statistics#dl_count_distinct) - Count the number of distinct values.
* [dl.count.nulls](Statistics#dl_count_nulls) - Count the number of null or undefined values.
* [dl.unique](Statistics#dl_unique) - Collect unique values and associated counts.
* [dl.median](Statistics#dl_median) - Compute the median of an array of values.
* [dl.quantile](Statistics#dl_quantile) - Compute the quantile of a sorted array of numbers.
* [dl.mean](Statistics#dl_mean) - Compute the mean (average) of an array of numbers.
* [dl.variance](Statistics#dl_variance) - Compute the sample variance of an array of numbers.
* [dl.stdev](Statistics#dl_stdev) - Compute the sample standard deviation of an array of numbers.
* [dl.modeskew](Statistics#dl_modeskew) - Compute the Pearson mode skewness of an array of numbers.
* [dl.extent](Statistics#dl_extent) - Find the minimum and maximum of an array of values.
* [dl.extent.index](Statistics#dl_minIndex) - Find the integer indices of the minimum and maximum values.
* [dl.dot](Statistics#dl_dot) - Compute the dot product of two arrays of numbers.
* [dl.rank](Statistics#dl_rank) - Compute ascending rank scores for an array of values.
* [dl.cor](Statistics#dl_cor) - Compute the sample product-moment correlation of two arrays of numbers.
* [dl.cor.rank](Statistics#dl_cor_rank) - Compute the Spearman rank correlation of two arrays of values.
* [dl.cor.dist](Statistics#dl_cor_dist) - Compute the distance correlation of two arrays of numbers.
* [dl.dist](Statistics#dl_dist) - Compute the vector distance between two arrays of numbers.
* [dl.dist.mat](Statistics#dl_dist_mat) - Construct a mean-centered distance matrix for an array of numbers.
* [dl.entropy](Statistics#dl_entropy) - Compute the Shannon entropy of an array of counts.
* [dl.entropy.normalized](Statistics#dl_entropy_normalized) - Compute normalized Shannon entropy of an array of counts.
* [dl.entropy.mutual](Statistics#dl_entropy_mutual) - Compute the mutual information between two discrete variables.
* [dl.histogram](Statistics#dl_histogram) - Compute a histogram for an array of values.
* [dl.profile](Statistics#dl_profile) - Compute a profile of summary statistics for a variable.
* [dl.summary](Statistics#dl_summary) - Compute profiles for all variables in a data set.

## [Utilities](Utilities)

### [Type Checkers](Utilities#TypeCheckers)
* [dl.isObject](Utilities#dl_isObject) - Check if a value is an Object.
* [dl.isFunction](Utilities#dl_isFunction) - Check if a value is a Function.
* [dl.isString](Utilities#dl_isString) - Check if a value is a String.
* [dl.isArray](Utilities#dl_isArray) - Check if a value is an Array.
* [dl.isNumber](Utilities#dl_isNumber) - Check if a value is a Number.
* [dl.isBoolean](Utilities#dl_isBoolean) - Check if a value is a Boolean.
* [dl.isDate](Utilities#dl_isDate) - Check if a value is a Date.
* [dl.isNotNull](Utilities#dl_isNotNull) - Check if a value is not null or undefined.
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
* [dl.mutator](Utilities#dl_mutator) - Parse a string property descriptor to a mutator (setter) function.

### [Sorting](Utilities#Sorting)
* [dl.comparator](Utilities#dl_comparator) - Generate a comparison function based on provided fields.
* [dl.cmp](Utilities#dl_cmp) - Default comparison function across data types.
* [dl.numcmp](Utilities#dl_numcp) - Default comparison function for numerical data.
* [dl.stablesort](Utilities#dl_stablesort) - Sorting method with guaranteed stable ordering.

### [Strings](Utilities#Strings)
* [dl.keystr](Utilities#dl_keystr) - Map an array of values to a string to use as a hash key.
* [dl.startsWith](Utilities#dl_startsWith) - Check if a string starts with a given prefix.
* [dl.truncate](Utilities#dl_truncate) - Truncate a string value to limit its length.
* [dl.template](Utilities#dl_template) - Generate a string template function for data objects.

### [Miscellaneous](Utilities#Misc)
* [dl.isNode](Utilities#dl_isNode) - Boolean flag indicating if we are running server-side.
* [dl.identity](Utilities#dl_identity) - Identity function that simply returns an input value.
* [dl.true](Utilities#dl_true) - Function that simply returns true.
* [dl.false](Utilities#dl_false) - Function that simply returns false.
