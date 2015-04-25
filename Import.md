> [Wiki](Home) ▸ [[API Reference]] ▸ **Import**

## Data Import

<a name="dl_load" href="Import#dl_load">#</a>
dl.<b>load</b>(<i>options</i>[, <i>callback</i>])

Load data from a URL or file. This method does not perform any parsing, it simply returns the loaded data as either a Buffer or String instance, depending on the execution environment. To also parse the data, see the [read](#dl_read) method or any of the format-specific data loading helpers.

The _options_ hash may contain the following entries:
- _url_: The url to load. On the server-side, local files can be specified using the `file://` protocol prefix.
- _baseURL_: A base URL prefix to append to the provided url value. This is useful to include in applications that load multiple data sets from the same domain.
- _domainWhiteList_: An array of allowed domains from which to load data. If provided, requests to any domains not included in the white list will be denied. This is useful for enforcing security restrictions.
- _file_: (server-side only) If _url_ is omitted, specifies a local file to load.

If _callback_ is provided, loading will be done asynchronously. Results or errors will be returned by invoking the callback. If _callback_ is not provided, loading will be performed synchronously, and this method will directly return the loaded data.

Synchronous execution is provided to support rapid exploration and experimentation. However, it should **not** be used in production deployments, as blocking the UI while waiting for a file to load can severely damage the user experience.

```javascript
// load synchronously
var data = dl.load({url: 'data.json'});

// load asynchronously
dl.load({url: 'data.json'}, function(err, data) {
	if (err) {
	  // handle error...
	} else {
	  // do something with data!
	}
});
```

<a name="dl_read" href="Import#dl_read">#</a>
dl.<b>read</b>(<i>data</i>[, <i>format</i>])

Parse loaded data according to the given format. The _data_ argument should be either a String or Buffer instance (for example, the result of calling [load](#dl_load)).

The _format_ hash contents may depend on the data format (see below). Common options include:
* _type_: The data format type, for example `json`, `csv`, `tsv`, `topojson` or `treejson`.
* _property_: For JSON types, specifies a property of the loaded JSON to reference. This is useful if a loaded JSON file contains multiple data sets and one would like to parse data under a specific property.
* _parse_: When set to `'auto'` (the default), the method will perform type inference to guess the data types of each variable. Alternatively, users can provide specific parsing rules through an input hash of variable name, data type pairs (for example: `{'timestamp': 'date', 'price': 'number'}`). The valid data type options are `'number'`, `'boolean'`, `'date'`, and `'string'`.

<a name="dl_json" href="Import#dl_json">#</a>
dl.<b>json</b>(<i>options</i>[, <i>format</i>, <i>callback</i>])

Load and parse JSON data file.

<a name="dl_csv" href="Import#dl_csv">#</a>
dl.<b>csv</b>(<i>options</i>[, <i>format</i>, <i>callback</i>])

Load and parse CSV (comma-separated values) data file.

<a name="dl_tsv" href="Import#dl_tsv">#</a>
dl.<b>tsv</b>(<i>options</i>[, <i>format</i>, <i>callback</i>])

Load and parse TSV (tab-separated values) data file.

<a name="dl_topojson" href="Import#dl_topojson">#</a>
dl.<b>topojson</b>(<i>options</i>[, <i>format</i>, <i>callback</i>])

Load and parse TopoJSON data file.

<a name="dl_treejson" href="Import#dl_treejson">#</a>
dl.<b>treejson</b>(<i>options</i>[, <i>format</i>, <i>callback</i>])

Load and parse JSON file containing hierarchical (tree) data.