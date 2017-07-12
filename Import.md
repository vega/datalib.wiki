> [Wiki](Home) ▸ [[API Reference]] ▸ **Import**

## Data Import

<a name="dl_load" href="Import#dl_load">#</a>
dl.<b>load</b>(<i>options</i>[, <i>callback</i>])

Load data from a URL or file. This method does not perform any parsing, it simply returns the loaded data as either a Buffer or String instance, depending on the execution environment. To also parse the data, see the [read](#dl_read) method or any of the format-specific data loading helpers.

The _options_ hash may contain the following entries:
- _url_: The url to load. On the server-side, local files can be specified using the `file://` protocol prefix.
- _baseURL_: A base URL prefix to append to the provided url value. This is useful to include in applications that load multiple data sets from the same domain.
- _domainWhiteList_: An array of allowed domains from which to load data. If provided, requests to any domains not included in the white list will be denied. This is useful for enforcing security restrictions.
- _headers_: An object of key-values indicating custom request headers, used only when loading via HTTP. These headers will be combined with (and, in the case of shared keys, overwrite) the headers specified in [dl.load.headers](Import#dl_load_headers).
- _file_: (server-side only) If _url_ is omitted, specifies a local file to load.

If _callback_ is provided, loading will be done asynchronously. Results or errors will be returned by invoking the callback. If _callback_ is not provided, loading will be performed synchronously, and this method will directly return the loaded data.

Synchronous execution is provided to support rapid exploration and console experimentation. However, it should **not** be used in production deployments, as blocking the UI while waiting for a file to load can severely damage performance and the user experience.

```javascript
// load synchronously
var data = dl.load({url: 'data.json'});
```

```javascript
// load asynchronously
dl.load({url: 'data.json'}, function(err, data) {
  if (err) {
    // handle error...
  } else {
    // do something with data!
  }
});
```

<a name="dl_load_headers" href="Import#dl_load_headers">#</a>
dl.load.<b>headers</b>

An object containing custom request headers to include with all HTTP requests. Defaults to an empty object. One can either set properties on this object directly or replace it with another object.

```javascript
dl.load.headers['User-Agent'] = 'datalib'; // add header
dl.load.headers = {'User-Agent': 'datalib'}; // replace headers
```
<a name="dl_load_useXHR" href="Import#dl_load_useXHR">#</a>
dl.load.<b>useXHR</b>

Boolean flag indicating if XMLHttpRequest (XHR) should be used for file loading. By default, XHR is used in the browser environment, otherwise standard server-side modules for file and url loading are used. This flag is automatically set at load time by looking for the presence of `XMLHttpRequest` in the global scope. The flag can be directly set as well (e.g., to force use of a shim XHR module for testing purposes), but this should not be done unless you know what you are doing!

<a name="dl_load_sanitizeURL" href="Import#dl_load_sanitizeURL">#</a>
dl.load.<b>sanitizeURL</b>

Checks and potentially modifies a URL based on the given load configuration. This method is used internally by [dl.load](#dl_load) to ensure the URL is valid and to add additional protocol and hostname information, if needed. This method accepts as input the same parameter object accepted by [dl.load](#dl_load) and returns either a URL string or `null` if the URL is invalid or disallowed. If desired, clients can overwrite this method to perform their own URL sanitization procedure.

<a name="dl_read" href="Import#dl_read">#</a>
dl.<b>read</b>(<i>data</i>[, <i>format</i>])

Parse loaded data according to the given format. The _data_ argument should be either a String or Buffer instance (for example, the result of calling [dl.load](#dl_load)).

The _format_ hash contents may depend on the data format (see below). Common options include:
* _type_: The data format type, for example `json`, `csv`, `tsv`, `topojson` or `treejson`.
* _property_: For JSON types, specifies a property of the loaded JSON to reference. This is useful if a loaded JSON file contains multiple data sets and one would like to parse data under a specific property.
* _parse_: When set to `'auto'` (the default), the method will perform type inference (using [dl.read.types](#dl_read_types)) to guess the data types of each variable. Alternatively, users can provide specific parsing rules through an input hash of variable name, data type pairs (for example: `{'timestamp': 'date', 'price': 'number'}`). The valid data type options are `'boolean'`, `'integer'`, `'number'`, `'date'`, and `'string'`.

The date data type takes an optional format (`'date:fmt'`). It uses d3-time-format's time formatting utilities and accepts a valid D3 time format pattern. Note that the format string must be quoted (e.g., `'%A'`).

```javascript
// read loaded csv data, automatically infer value types
var csv_data = dl.load({url: 'data/stocks.csv'});
var data = dl.read(csv_data, {type: 'csv', parse: 'auto'});
```

```javascript
// read loaded csv data, using provided value types
var csv_data = dl.load({url: 'data/stocks.csv'});
var data = dl.read(csv_data, {type: 'csv', parse: {'date': 'date', 'price': 'number'}});
```

```javascript
// read loaded topojson data, extract mesh of countries
var topojson = dl.load({url: 'data/world-110m.json'});
var data = dl.read(topojson, {type: 'topojson', mesh: 'countries'});
```

<a name="dl_type" href="Import#dl_type">#</a>
dl.<b>type</b>(<i>values</i>[, <i>accessor</i>])

Perform a type lookup for a set of input _values_. This method will look for the first non-null element in the input array and return the type (`'boolean'`, `'number'`, `'date'`, or `'string'`) of that value. This method does **not** perform type inference: it will not attempt to parse string values (see [dl.type.infer](#dl_type_infer) instead).

```javascript
dl.type([null, 'a']); // 'string'
dl.type([1, 2, 3]);  // 'number'
```

<a name="dl_type_all" href="Import#dl_type_all">#</a>
dl.type.<b>all</b>(<i>data</i>[, <i>fields</i>])

Perform type lookups for an input _data_ table. Returns an object whose keys are property names and whose values are the observed types. An optional _fields_ array may be specified, indicating which properties should be subject to type lookup; if unspecified, lookup will be performed for all property names found on the first object in the input _data_ array. Internally, this method calls [dl.type](#dl_type) for each field.

```javascript
var table = [{a:true, b:1.2, c:"x"}, {a:false, b:3.7, c:"y"}];
var types = dl.type.all(table); // {a: 'boolean', b: 'number', c: 'string'}
```

<a name="dl_type_infer" href="Import#dl_type_infer">#</a>
dl.type.<b>infer</b>(<i>values</i>[, <i>accessor</i>, <i>ignore</i>])

Perform type inference for a set of input _values_, recognizing both primitive JavaScript data types and string-encoded data. An optional _accessor_ function may be specified, which is equivalent to calling _values.map(accessor)_ before performing type inference. The optional _ignore_ argument takes a `RegExp` or object with a `test` method: if `test` returns `true` for a value, that value will be ignored by the inference procedure. Returns a string-valued type name of (in precedence order) `'boolean'`, `'integer'`, `'number'`, `'date'`, or `'string'`. Type inference is performed by testing the type of each value, ignoring null, undefined or NaN values. The most specific type that passes all type checks is then returned. The integer type assumes 32-bit integers, larger integer values will be treated as more general numbers. String values of numbers that include decimal points (`'3.0'`) will parse as integers if the numerals after the decimal point are always zero. The date type applies to date-formatted strings; this method will consider UNIX timestamps to be number-typed values.

```javascript
dl.type.infer([1, 2, 3]); // 'integer'
dl.type.infer(['1', '2', '3']); // 'integer'
dl.type.infer([1.0, 2.3, 3.2]); // 'number'
dl.type.infer(['a', 'b', null, 'c']); // 'string'
dl.type.infer(['true', 'false']); // 'boolean'
dl.type.infer(['1/1/2010', '5/5/2015']); // 'date'
dl.type.infer([12, true, 'hello world']); // 'string'
```

<a name="dl_type_inferAll" href="Import#dl_type_inferAll">#</a>
dl.type.<b>inferAll</b>(<i>data</i>[, <i>fields</i>, <i>ignore</i>])

Perform type inference for an input _data_ table. Returns an object whose keys are property names and whose values are the inferred types. An optional _fields_ array may be specified, indicating which properties should be subject to type inference; if unspecified, type inference will be performed for all property names found on the first object in the input _data_ array. The optional _ignore_ argument takes a `RegExp` or object with a `test` method: if `test` returns `true` for a value, that value will be ignored by the inference procedure. Internally, this method calls [dl.type.infer](#dl_type_infer) for each field.

```javascript
var table = [{a:1, b:1.2, c:"x"}, {a:4, b:3.7, c:"y"}];
var types = dl.type.inferAll(table); // {a: 'integer', b: 'number', c: 'string'}
```

<a name="dl_json" href="Import#dl_json">#</a>
dl.<b>json</b>(<i>options</i>[, <i>format</i>, <i>callback</i>])

Convenience method to load and parse a JSON data file. The _options_ argument can be either a URL string or an options hash, as accepted by [dl.load](#dl_load). If provided, the optional _format_ argument is passed as a parameter to [dl.read](#dl_read). If _callback_ is provided, loading will be done asynchronously. Results or errors will be returned by invoking the callback. If _callback_ is not provided, loading will be performed synchronously, and this method will directly return the loaded and parsed data.

```javascript
// import json data from relative URL
var data = dl.json('data/table.json');
```

<a name="dl_csv" href="Import#dl_csv">#</a>
dl.<b>csv</b>(<i>options</i>[, <i>format</i>, <i>callback</i>])

Convenience method to load and parse a CSV (comma-separated values) data file. The _options_ argument can be either a URL string or an options hash, as accepted by [dl.load](#dl_load). If provided, the optional _format_ argument is passed as a parameter to [dl.read](#dl_read). If _callback_ is provided, loading will be done asynchronously. Results or errors will be returned by invoking the callback. If _callback_ is not provided, loading will be performed synchronously, and this method will directly return the loaded and parsed data.

```javascript
// import csv data, automatically infer value types
var data = dl.csv('data/stocks.csv');
```

```javascript
// import csv data, using provided value types
var data = dl.csv('data/stocks.csv', {parse: {'date': 'date', 'price': 'number'}});
```

<a name="dl_tsv" href="Import#dl_tsv">#</a>
dl.<b>tsv</b>(<i>options</i>[, <i>format</i>, <i>callback</i>])

Convenience method to load and parse a TSV (tab-separated values) data file. The _options_ argument can be either a URL string or an options hash, as accepted by [dl.load](#dl_load). If provided, the optional _format_ argument is passed as a parameter to [dl.read](#dl_read). If _callback_ is provided, loading will be done asynchronously. Results or errors will be returned by invoking the callback. If _callback_ is not provided, loading will be performed synchronously, and this method will directly return the loaded and parsed data.

```javascript
// import tsv data, automatically infer value types
var data = dl.tsv('data/stocks.tsv');
```

```javascript
// import tsv data, using provided value types
var data = dl.tsv('data/stocks.tsv', {parse: {'date': 'date', 'price': 'number'}});
```

<a name="dl_dsv" href="Import#dl_dsv">#</a>
dl.<b>dsv</b>(<i>options</i>, <i>format</i>[, <i>callback</i>])

Convenience method to load and parse delimited text data with a custom delimiter. The _options_ argument can be either a URL string or an options hash, as accepted by [dl.load](#dl_load). The _format_ argument is passed as a parameter to [dl.read](#dl_read), here it is required and must have a property `delimiter` with a string value indicating the field separator in the text. If _callback_ is provided, loading will be done asynchronously. Results or errors will be returned by invoking the callback. If _callback_ is not provided, loading will be performed synchronously, and this method will directly return the loaded and parsed data.

```javascript
// import pipe-delimited data, automatically infer value types
var data = dl.dsv('data/stocks.txt', {delimiter: '|'});
```

```javascript
// import pipe-delimited data, using provided value types
var data = dl.dsv('data/stocks.txt', {
  delimiter: '|',
  parse: {'date': 'date', 'price': 'number'}
});
```

<a name="dl_topojson" href="Import#dl_topojson">#</a>
dl.<b>topojson</b>(<i>options</i>[, <i>format</i>, <i>callback</i>])

Convenience method to load and parse a TopoJSON data file. The _options_ argument can be either a URL string or an options hash, as accepted by [dl.load](#dl_load). If provided, the optional _format_ argument is passed as a parameter to [dl.read](#dl_read). If _callback_ is provided, loading will be done asynchronously. Results or errors will be returned by invoking the callback. If _callback_ is not provided, loading will be performed synchronously, and this method will directly return the loaded and parsed data.

Additional _format_ options for TopoJSON data:
* _feature_: The name of the feature set to extract from the TopoJSON file.
* _mesh_: The name of the mesh to extract from the TopoJSON file.
One (and only one) of either _feature_ or _mesh_ are **required** for successful TopoJSON parsing. Both feature and mesh names must defined within the top-level TopoJSON `objects` property.

```javascript
// import topojson data, extract mesh of countries
var data = dl.topojson('data/world-110m.json', {mesh: 'countries'});
```

<a name="dl_treejson" href="Import#dl_treejson">#</a>
dl.<b>treejson</b>(<i>options</i>[, <i>format</i>, <i>callback</i>])

Convenience method to load and parse a JSON file of hierarchical (tree) data. The _options_ argument can be either a URL string or an options hash, as accepted by [dl.load](#dl_load). If provided, the optional _format_ argument is passed as a parameter to [dl.read](#dl_read). If _callback_ is provided, loading will be done asynchronously. Results or errors will be returned by invoking the callback. If _callback_ is not provided, loading will be performed synchronously, and this method will directly return the loaded and parsed data.

Additional _format_ options for tree JSON data:
* _children_: For each object (node), the name of the property containing an array of child objects (nodes). If not specified, the property name `'children'` is used by default.

```javascript
// import treejson data, with explicit indication of children property
var tree = dl.treejson('data/flare.json', {children: 'children'});
```