> [Wiki](Home) ▸ [[API Reference]] ▸ **Group-By**

## Group-By Aggregation

<a name="dl_groupby" href="Group-By#dl_groupby">#</a>
dl.<b>groupby</b>([<i>field</i>, ...])

Create a group-by aggregation query. Accepts one or more _fields_ by which to group values, either as an array of fields (`groupby([field1, field2])`) or via variable-length arguments (`groupby(field1, field2)`).

Each _field_ argument can be one of the following:
- A string indicating the field name to group by. This string will be used both to generate an accessor for extracting group-by values and as the output field name.
- An accessor function that extracts values to group by. The output field name will be the first valid value of `dl.name(field)`, `field.name`, or an automatically generated name as fallback.
- A field definition object with the syntax `{name: string, get: function}`. If the _get_ accessor function is omitted, it will be generated using the _name_ property.

Returns a group-by aggregator object, which includes methods for specifying summary aggregations, adding or removing values from the aggregation, and returning the aggregated results. See below for all supported methods.

If no summary aggregations are specified (via [groupby.summarize](#groupby_summarize) or [groupby.count](#groupby_count)), the default summary is to collect an array of values for each group. This is equivalent to explicitly calling `summarize({'*':'values'})`.

```javascript
var array = [{a:1, b:1}, {a:1, b:2}, {a:2, b:3}, {a:2, b:4}];
dl.groupby('a').execute(array);
// [
//  {a: 1, values: [{a:1, b:1}, {a:1, b:2}]},
//  {a: 2, values: [{a:2, b:3}, {a:2, b:4}]}
// ]
```

<a name="groupby_stream" href="Group-By#groupby_stream">#</a>
groupby.<b>stream</b>([<i>flag</i>])

Indicate if a query should accept streaming removes. If _flag_ is true, streaming removals via the [remove](#groupby_remove) function will be supported. Otherwise, only streaming [insert](#groupby_insert) calls will be supported and any invocation of `remove` will result in a thrown error. In order to properly initialize the necessary data structures for streaming removes, this method **must** be called prior to [summarize](#groupby_summarize) or [count](#groupby_count).

If this method is invoked without any arguments, it will simply return the current setting of the stream flag. Otherwise, invoking this method will set the stream flag and also clear the current summary aggregate specification.

```javascript
var add = [{a:1}, {a:1}, {a:1}, {a:2}];
var rem = [add[0], add[1]];
var cnt = dl.groupby('a')
  .count()
  .insert(add)
  .remove(rem) // Error! Stream is not set to true.
  .result();
```

```javascript
var add = [{a:1}, {a:1}, {a:1}, {a:2}];
var rem = [add[0], add[1]];
var cnt = dl.groupby('a')
  .stream(true) // request support for streaming removes
  .count()
  .insert(add)
  .remove(rem)
  .result(); // [{a:1, count:1}, {a:2, count:2}]
```

<a name="groupby_key" href="Group-By#groupby_key">#</a>
groupby.<b>key</b>([<i>accessor</i>])

Provides an _accessor_ for a unique key value for every input object to an aggregation. If provided, this key value will be used to determine object equality for purposes of streaming removes. If a key value is not provided or is `null`, strict equality of objects is required for streaming removal. If this method is invoked without any arguments it will return the current key value, otherwise it returns the aggregator instance to support method chaining.

<a name="groupby_summarize" href="Group-By#groupby_summarize">#</a>
groupby.<b>summarize</b>(<i>aggregates</i>)

Specify summary _aggregates_ to compute for each group. This method supports two argument formats: a convenient short format and a more complete long format.

The short format uses a single object hash that maps from field names to one or more aggregation functions: `{'foo': 'valid', 'bar': ['sum', 'median']}`. The aggregation function can be either a single string or an array of strings, each a valid aggregation function name.

The long format uses an array of per-field aggregate specification objects. The previous short format example translates to the long format argument `[{name: 'foo', ops: ['valid']}, {name: 'bar', ops: ['sum, median']}]`.

**Aggregate specifications** support the following properties:
- _name_: The name of the field to aggregate (**required**). This name will be used to generate output field names. It will also be used to generate an accessor for input data if the _get_ property is not specified.
- _get_: An optional accessor (function or property string) to extract values from input data.
- _ops_: An array of aggregate functions (**required**). See below for the supported aggregates.
- _as_: An optional array of names to use for the output fields. By default, the aggregator will automatically create output field names of the form _op_name_ (e.g., `sum_bar`, `median_bar`). The _as_ array provides a set of custom names to use instead. The array should be the same length as the _ops_ array. Standard automatic name generation is used for `null` entries.

The supported **aggregation functions** are:
- _'values'_: Builds up an array of all input objects in the group.
- _'count'_: Count the total number of elements in the group.
- _'valid'_: Count values that are not `null`, `undefined` or `NaN`. See [dl.count.valid](Statistics#dl_count_valid).
- _'missing'_: Count the number of `null` or `undefined` values. See [dl.count.missing](Statistics#dl_count_missing).
- _'distinct'_: Count the number distinct values. See [dl.count.distinct](Statistics#dl_count_distinct).
- _'sum'_: Compute the sum of values in a group. See [dl.sum](Statistics#dl_sum).
- _'mean'_: Compute the mean (average) of values in a group. See [dl.mean](Statistics#dl_mean).
- _'average'_: Compute the mean (average) of values in a group. Identical to _'mean'_.
- _'variance'_: Compute the sample variance of values in a group. See [dl.variance](Statistics#dl_variance).
- _'variancep'_: Compute the population variance of values in a group.
- _'stdev'_: Compute the sample standard deviation of values in a group. See [dl.stdev](Statistics#dl_stdev).
- _'stdevp'_: Compute the population standard deviation of values in a group.
- _'median'_: Compute the median of values in a group. See [dl.median](Statistics#dl_median).
- _'q1'_: Compute the lower quartile boundary of values in a group. See [dl.quartile](Statistics#dl_quartile).
- _'q3'_: Compute the upper quartile boundary of values in a group. See [dl.quartile](Statistics#dl_quartile).
- _'modeskew'_: Compute the mode skewness of values in a group. See [dl.modeskew](Statistics#dl_modeskew).
- _'min'_: Compute the minimum value in a group. See [dl.extent](Statistics#dl_extent).
- _'max'_: Compute the maximum value in a group. See [dl.extent](Statistics#dl_extent).
- _'argmin'_: Find the input object that minimizes the value in a group.
- _'argmax'_: Find the input object that maximizes the value in a group.

Many of the aggregation functions above are straightforward, but a few deserve additional discussion. 

The _'values'_ and _'count'_ functions operate directly on the input objects and return the same value regardless of the provided field name. Similar to SQL's `count(*)`, these can be specified with the special name `'*'`, as in `summarize({'*':'count'})`.

The _'argmin'_ and _'argmax'_ functions are a bit unusual: instead of returning the minimum or maximum value of a field, they return the original input object that contains the minimum or maximum value. This can be useful for retrieving another field associated with the minimum or maximum value (e.g., for each region, in which year did I have the maximum revenue?). If multiple entries share the minimum or maximum value, the first observed input object will be returned.

```javascript
// summarize with short format arguments
var data = [{foo: 1, bar: 1}, {foo: 1, bar: 2}, {foo: null, bar: 3}];
dl.groupby()
  .summarize({'foo': 'valid', 'bar': ['sum', 'median']})
  .execute(data); // {valid_foo: 2, sum_bar: 6, median_bar: 2}
```

```javascript
// summarize with long format arguments
var data = [{foo: 1, bar: 1}, {foo: 1, bar: 2}, {foo: null, bar: 3}];
dl.groupby().summarize([
    {name: 'foo', ops: ['valid']},
    {name: 'bar', ops: ['sum', 'median'], as: ['s', 'm']}
  ])
  .execute(data); // {valid_foo: 2, s: 6, m: 2}
```

<a name="groupby_count" href="Group-By#groupby_count">#</a>
groupby.<b>count</b>()

Specify a single count summary aggregate. This is a convenience shorthand for `summarize({'*':'count'})`.

```javascript
var data = [{a:1}, {a:1}, {a:2}, {a:3}];
dl.groupby('a').count().execute(data);
// [{a:1, count:2}, {a:2, count:1}, {a:3, count:1}]
```

<a name="groupby_execute" href="Group-By#groupby_execute">#</a>
groupby.<b>execute</b>(<i>values</i>)

Clear the current aggregation state, run the query on a new set of values, and return the result. This method is a convenience shorthand for `clear().insert(values).result()`.

<a name="groupby_insert" href="Group-By#groupby_insert">#</a>
groupby.<b>insert</b>(<i>values</i>)

Add values to the aggregation. This method supports streaming updates of additional input objects. Call [result](#groupby_result) to then retrieve the current aggregation results.

<a name="groupby_remove" href="Group-By#groupby_remove">#</a>
groupby.<b>remove</b>(<i>values</i>)

Remove values from the aggregation. In order to remove results from a query the streaming flag must be set using `stream(true)` (see [groupby.stream](#groupby_stream)). Otherwise, this method will throw an error when invoked.

<a name="groupby_result" href="Group-By#groupby_result">#</a>
groupby.<b>result</b>()

Return the current group-by aggregation result, which is an array of objects (one per group) containing summary aggregates. Call this method after a series of [insert](#groupby_insert) and/or [remove](#groupby_remove) actions to retrieve the results.

<a name="groupby_clear" href="Group-By#groupby_clear">#</a>
groupby.<b>clear</b>()

Clear all current results from the query. The group-by fields and summary aggregate definitions will be retained, but all computed groups and aggregate summary values will be cleared.

<a name="groupby_accessors" href="Group-By#groupby_accessors">#</a>
groupby.<b>accessors</b>(<i>fields</i>)

Rewire summary accessor functions for use with other data. In some cases one might wish to compute combined aggregate values over multiple data sets. If those data sets use the same property names, then one can simply call [insert](#groupby_insert) as needed. However, if the data set use different property names, the summary aggregate definitions may need to be updated to use different accessor functions to retrieve the values. This method performs this reassignment.

The input value is an object hash that maps from field names to accessors (functions or strings that serve as input to [dl.accessor](Utilities#dl_accessor)). The summary aggregate specification is then updated to use the provided accessors for those fields.

```javascript
var data1 = [{foo:1}, {foo:2}],
    data2 = [{bar:3}, {bar:4}];

// set up initial aggregate for first data set
var query = dl.groupby().summarize({'foo':'sum'}).insert(data1);

// rewire accessor and insert second data set
query.accessors({'foo':'bar'}).insert(data2);

// retrieve the result
query.result(); // {foo_sum: 10}
```