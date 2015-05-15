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

If no summary aggregations are specified (via [groupby.summarize](#groupby_summarize) or [groupby.count](#groupby_count)), the default is to collect an array of values for each group. This is equivalent to explicitly calling `summarize({'*':'data'})`.

```javascript
var array = [{a:1, b:1}, {a:1, b:2}, {a:2, b:3}, {a:2, b:4}];
dl.groupby('a').execute(array);
// [
//  {data: [{a:1, b:1}, {a:1, b:2}]},
//  {data: [{a:2, b:3}, {a:2, b:4}]}
// ]
```

<a name="groupby_stream" href="Group-By#groupby_stream">#</a>
groupby.<b>stream</b>([<i>flag</i>])

Indicate if a query should accept streaming removes. If _flag_ is true, streaming removals via the [remove](#groupby_remove) function will be supported. Otherwise, only streaming [insert](#groupby_insert) calls will be supported and any invocation of `remove` will result in a thrown error. In order to properly initialize the necessary data structures for streaming removes, this method **must** be called prior to [summarize](#groupby_summarize) or [count](#groupby_count). Invoking this method will clear the current summary aggregate specification!

<a name="groupby_summarize" href="Group-By#groupby_summarize">#</a>
groupby.<b>summarize</b>(<i>aggregates</i>)

Specify summary aggregates (min, max, median, etc.).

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

Clear the current aggregation state, tun the query on a new set of values and return the result. This method is a convenience shorthand for `clear().insert(values).result()`.

<a name="groupby_insert" href="Group-By#groupby_insert">#</a>
groupby.<b>insert</b>(<i>values</i>)

Insert values to the aggregation query.

<a name="groupby_remove" href="Group-By#groupby_remove">#</a>
groupby.<b>remove</b>(<i>values</i>)

Remove values from the aggregation query. In order to remove results from a query the streaming flag must be set using `stream(true)` (see [groupby.stream](#groupby_stream)). Otherwise, this method will throw an error when invoked.

<a name="groupby_result" href="Group-By#groupby_result">#</a>
groupby.<b>result</b>()

Return the current group-by aggregation result, which is an array of objects (one per group) containing summary aggregates. Call this method after a series of [insert](#groupby_insert) and [remove](#groupby_remove) actions to retrieve the results.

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