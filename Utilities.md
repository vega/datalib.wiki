> [Wiki](Home) ▸ [[API Reference]] ▸ **Utilities**

## Utilities

<a name="TypeCheckers"></a>
### Type Checkers

<a name="dl_isObject" href="Utilities#dl_isObject">#</a>
dl.<b>isObject</b>(<i>value</i>)

Checks if _value_ is an Object.

<a name="dl_isFunction" href="Utilities#dl_isFunction">#</a>
dl.<b>isFunction</b>(<i>value</i>)

Checks if _value_ is a Function.

<a name="dl_isString" href="Utilities#dl_isString">#</a>
dl.<b>isString</b>(<i>value</i>)

Checks if _value_ is a String.

<a name="dl_isArray" href="Utilities#dl_isAray">#</a>
dl.<b>isArray</b>(<i>value</i>)

Checks if _value_ is an Array.

<a name="dl_isNumber" href="Utilities#dl_isNumber">#</a>
dl.<b>isNumber</b>(<i>value</i>)

Checks if _value_ is a Number.

<a name="dl_isBoolean" href="Utilities#dl_isBoolean">#</a>
dl.<b>isBoolean</b>(<i>value</i>)

Checks if _value_ is a Boolean.

<a name="dl_isDate" href="Utilities#dl_isDate">#</a>
dl.<b>isDate</b>(<i>value</i>)

Checks if _value_ is a Date.

<a name="dl_isValid" href="Utilities#dl_isValid">#</a>
dl.<b>isValid</b>(<i>value</i>)

Checks if _value_ is not null, undefined or NaN.

<a name="dl_isBuffer" href="Utilities#dl_isBuffer">#</a>
dl.<b>isBuffer</b>(<i>value</i>)

Checks if _value_ is a Buffer instance.


<a name="TypeConversion"></a>
### Type Conversion

<a name="dl_number" href="Utilities#dl_number">#</a>
dl.<b>number</b>(<i>value</i>)

Coerce _value_ to a Number, ignoring nulls. Empty strings are mapped to null values.

<a name="dl_boolean" href="Utilities#dl_boolean">#</a>
dl.<b>boolean</b>(<i>value</i>)

Coerce _value_ to a Boolean, ignoring nulls.  Empty strings are mapped to null values.

<a name="dl_date" href="Utilities#dl_date">#</a>
dl.<b>date</b>(<i>value</i>)

Coerce (parse) _value_ to a Date, ignoring nulls.  Empty strings are mapped to null values.

<a name="dl_array" href="Utilities#dl_array">#</a>
dl.<b>array</b>(<i>value</i>)

If _value_ is an array or null, returns it as-is. Otherwise, returns the single-element array _[value]_.

<a name="dl_str" href="Utilities#dl_str">#</a>
dl.<b>str</b>(<i>value</i>)

Coerce _value_ to a JSON-style string with quotation characters escaped as needed.


<a name="Objects"></a>
### Object Helpers

<a name="dl_duplicate" href="Utilities#dl_duplicate">#</a>
dl.<b>duplicate</b>(<i>value</i>)

Creates a deep duplicate of an object. Internally, this method round-trips the value through `JSON.stringify` and `JSON.parse`. As a result, non-JSON-serializable values (for example, Function objects) are not duplicated.

<a name="dl_equal" href="Utilities#dl_equal">#</a>
dl.<b>equal</b>(<i>a</i>, <i>b</i>)

Checks if _a_ and _b_ are deeply equal. Internally, this method calls `JSON.stringify` and compares the resulting strings. As a result, any non-JSON-serializable values will not be compared.

<a name="dl_extend" href="Utilities#dl_extend">#</a>
dl.<b>extend</b>(<i>object</i>[, <i>a</i>, <i>b</i>, …])

Extend _object_ by copying (in order) the properties of all other input objects.

<a name="dl_keys" href="Utilities#dl_keys">#</a>
dl.<b>keys</b>(<i>object</i>)

Extract and return an array of _object_'s keys. All properties of _object_, including those defined up the prototype chain, will be returned.

<a name="dl_vals" href="Utilities#dl_vals">#</a>
dl.<b>vals</b>(<i>object</i>)

Extract and return an array of an _object_'s values. Values for all properties of _object_, including those defined up the prototype chain, will be returned.

<a name="dl_toMap" href="Utilities#dl_toMap">#</a>
dl.<b>toMap</b>(<i>array</i>[, <i>accessor</i>])

Generate a boolean map object for _array_. An optional _accessor_ function or property string may be specified, which is equivalent to calling _array.map(dl.$(accessor))_ before generating the map.

```javascript
dl.toMap([1, 2, 3, 'a', 1]); // {'1': 1, '2': 1, '3': 1, 'a': 1}
dl.toMap([{x:1}, {x:1}, {x:'a'}], 'x'); // {'1': 1, 'a': 1}
```

<a name="Properties"></a>
### Object Properties

<a name="dl_field" href="Utilities#dl_field">#</a>
dl.<b>field</b>(<i>string</i>)

Parse a _string_ property descriptor (e.g., "foo.bar") to an array.

```javascript
dl.field("foo.bar.baz"); // ['foo', 'bar', 'baz']
```

<a name="dl_accessor" href="Utilities#dl_accessor">#</a>
dl.<b>accessor</b>(<i>field</i>)

Parse a _field_ property descriptor and return a corresponding accessor (getter) function. If _field_ is a function or is null, it is returned as-is. Otherwise, _field_ is parsed using [dl.field](#dl_field) and the result is used to create an accessor function that returns the field value for an input object.

```javascript
dl.accessor('foo')({foo: 1, bar: 2}); // 1
```

<a name="dl_$" href="Utilities#dl_$">#</a>
dl.<b>$</b>(<i>field</i>)

Convenience shorthand for [dl.accessor](#dl_accessor).

```javascript
dl.$('foo')({foo: 1, bar: 2}); // 1
```

<a name="dl_mutator" href="Utilities#dl_mutator">#</a>
dl.<b>mutator</b>(<i>field</i>)

Parse a _field_ property descriptor and return a corresponding mutator (setter) function. The argument _field_ is parsed using [dl.field](#dl_field) and the result is used to create a mutator function that updates the field value for an input object.

```javascript
var obj = {foo: 1, bar: 2};
dl.mutator('foo')(obj, 3);
obj.foo === 3; // true
```

<a name="dl_$valid" href="Utilities#dl_$valid">#</a>
dl.<b>$valid</b>(<i>field</i>)

Create an accessor that indicates if an extracted value is valid. Valid values are those that are not `null`, `undefined`, or `NaN` (see [dl.isValid](#dl_isValid)).

```javascript
dl.$valid('foo')({foo: 'hello', bar: 2}); // true
dl.$valid('foo')({foo: null, bar: 2});    // false
```

<a name="dl_$length" href="Utilities#dl_$length">#</a>
dl.<b>$length</b>(<i>field</i>)

Create an accessor that extracts the length of String or Array values.

```javascript
dl.$length('foo')({foo: 'hello', bar: 2}); // 5
```

<a name="dl_$in" href="Utilities#dl_$in">#</a>
dl.<b>$in</b>(<i>field</i>, <i>valueset</i>)

Create an accessor that tests if an extracted value is contained in a set. The argument _valueset_ can either be an array of values or an object with set values as keys. If an object is provided, only keys that map to truthy values will be considered members of the set.

```javascript
dl.$in('foo', ['hello', 'world'])({foo: 'hello'});       // true
dl.$in('foo', ['hello', 'world'])({foo: 'bye'});         // false
dl.$in('foo', {'hello':1, 'world':1})({foo: 'hello'});   // true
dl.$in('foo', {'hello':1, 'world':1})({foo: 'goodbye'}); // false
dl.$in('foo', {'hello':0, 'world':1})({foo: 'hello'});   // false
```

<a name="dl_$year" href="Utilities#dl_$year">#</a>
dl.<b>$year</b>(<i>field</i>)

Create an accessor that extracts the year from Date or timestamp values.

```javascript
dl.$year('d')({d: new Date(2015, 4, 14, 7, 37)}); // 2015
```

<a name="dl_$utcYear" href="Utilities#dl_$utcYear">#</a>
dl.<b>$utcYear</b>(<i>field</i>)

Create an accessor that extracts the [Coordinated Universal Time (UTC)](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) year from Date or timestamp values.

```javascript
dl.$utcYear('d')({d: Date.UTC(2015, 4, 14, 7, 37)}); // 2015
```

<a name="dl_$month" href="Utilities#dl_$month">#</a>
dl.<b>$month</b>(<i>field</i>)

Create an accessor that extracts the month from Date or timestamp values.

```javascript
dl.$month('d')({d: new Date(2015, 4, 14, 7, 37)}); // 4 (May)
```

<a name="dl_$utcMonth" href="Utilities#dl_$utcMonth">#</a>
dl.<b>$utcMonth</b>(<i>field</i>)

Create an accessor that extracts the [Coordinated Universal Time (UTC)](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) month from Date or timestamp values.

```javascript
dl.$utcMonth('d')({d: Date.UTC(2015, 4, 14, 7, 37)}); // 4 (May)
```

<a name="dl_$date" href="Utilities#dl_$date">#</a>
dl.<b>$date</b>(<i>field</i>)

Create an accessor that extracts the date (day of the month) from Date or timestamp values.

```javascript
dl.$date('d')({d: new Date(2015, 4, 14, 7, 37)}); // 14
```

<a name="dl_$utcDate" href="Utilities#dl_$utcDate">#</a>
dl.<b>$utcDate</b>(<i>field</i>)

Create an accessor that extracts the [Coordinated Universal Time (UTC)](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) date (day of the month) from Date or timestamp values.

```javascript
dl.$utcDate('d')({d: Date.UTC(2015, 4, 14, 7, 37)}); // 14
```

<a name="dl_$day" href="Utilities#dl_$day">#</a>
dl.<b>$day</b>(<i>field</i>)

Create an accessor that extracts the day of the week from Date or timestamp values.

```javascript
dl.$day('d')({d: new Date(2015, 4, 14, 7, 37)}); // 4 (Thursday)
```

<a name="dl_$utcDay" href="Utilities#dl_$utcDay">#</a>
dl.<b>$utcDay</b>(<i>field</i>)

Create an accessor that extracts the [Coordinated Universal Time (UTC)](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) day of the week from Date or timestamp values.

```javascript
dl.$utcDay('d')({d: Date.UTC(2015, 4, 14, 7, 37)}); // 4 (Thursday)
```

<a name="dl_$hour" href="Utilities#dl_$hour">#</a>
dl.<b>$hour</b>(<i>field</i>)

Create an accessor that extracts the hour from Date or timestamp values.

```javascript
dl.$hour('d')({d: new Date(2015, 4, 14, 7, 37)}); // 7
```

<a name="dl_$utcHour" href="Utilities#dl_$utcHour">#</a>
dl.<b>$utcHour</b>(<i>field</i>)

Create an accessor that extracts the [Coordinated Universal Time (UTC)](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) hour from Date or timestamp values.

```javascript
dl.$utcHour('d')({d: Date.UTC(2015, 4, 14, 7, 37)}); // 7
```

<a name="dl_$minute" href="Utilities#dl_$minute">#</a>
dl.<b>$minute</b>(<i>field</i>)

Create an accessor that extracts the minutes from Date or timestamp values.

```javascript
dl.$minute('d')({d: new Date(2015, 4, 14, 7, 37)}); // 37
```

<a name="dl_$utcMinute" href="Utilities#dl_$utcMinute">#</a>
dl.<b>$utcMinute</b>(<i>field</i>)

Create an accessor that extracts the [Coordinated Universal Time (UTC)](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) minutes from Date or timestamp values.

```javascript
dl.$utcMinute('d')({d: Date.UTC(2015, 4, 14, 7, 37)}); // 37
```

<a name="dl_$second" href="Utilities#dl_$second">#</a>
dl.<b>$second</b>(<i>field</i>)

Create an accessor that extracts the seconds from Date or timestamp values.

```javascript
dl.$second('d')({d: new Date(2015, 4, 14, 7, 37, 29)}); // 29
```

<a name="dl_$utcSecond" href="Utilities#dl_$utcSecond">#</a>
dl.<b>$utcSecond</b>(<i>field</i>)

Create an accessor that extracts the [Coordinated Universal Time (UTC)](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) seconds from Date or timestamp values.

```javascript
dl.$utcSecond('d')({d: Date.UTC(2015, 4, 14, 7, 37, 29)}); // 29
```

<a name="Sorting"></a>
### Sorting

<a name="dl_comparator" href="Utilities#dl_comparator">#</a>
dl.<b>comparator</b>(<i>sortby</i>)

Given either a string or array of strings as input, return a comparator function (suitable for use by `Array.sort`) that sorts values according to the given fields. The argument _sortby_ can be either a single string or an array of strings. Each string value should indicate an object property to sort by. In addition, each string value may be prepended by `'+'` (to indicate ascending order, the default) or `'-'` (to indicate descending order).

```javascript
var list = [{a:3, b:2}, {a:1, b:4}, {a:2, b:2}];
list.sort(dl.comparator('a')); // [{a:1, b:4}, {a:2, b:2}, {a:3, b:2}];
list.sort(dl.comparator(['+b', '-a'])); // [{a:3, b:2}, {a:2, b:2}, {a:1, b:4}];
```

<a name="dl_cmp" href="Utilities#dl_cmp">#</a>
dl.<b>cmp</b>(<i>a</i>, <i>b</i>)

A default comparison function that sorts data in natural order.

<a name="dl_numcmp" href="Utilities#dl_numcmp">#</a>
dl.<b>numcmp</b>(<i>a</i>, <i>b</i>)

A default comparison function for numerical data.

<a name="dl_stablesort" href="Utilities#dl_stablesort">#</a>
dl.<b>stablesort</b>(<i>array</i>, <i>sortby</i>, <i>key</i>)

An alternative sorting method with guaranteed stable ordering. Sorts the input _array_ using the comparator function _sortby_. In the case of ties, elements are compared using their original index in the array. The required _key_ function argument should return a unique key value for each object.


<a name="Strings"></a>
### Strings

<a name="dl_keystr" href="Utilities#dl_keystr">#</a>
dl.<b>keystr</b>(<i>values</i>)

Map the _values_ array to a string to use as a hash key.

<a name="dl_startsWith" href="Utilities#dl_startsWith">#</a>
dl.<b>startsWith</b>(<i>string</i>, <i>prefix</i>)

Checks if _string_ starts with the given _prefix_.

<a name="dl_pad" href="Utilities#dl_pad">#</a>
dl.<b>pad</b>(<i>string</i>, <i>length</i>[, <i>position</i>, <i>padchar</i>)

Pads a _string_ such that it is exactly _length_ characters long. If the length of the input _string_ already matches of exceeds _length_ then it is returned as-is. The optional _position_ argument indicates to what side(s) of the string the padding should be applied. The accepted options are `'left'`, `'right'` or `'center'`; the default is `'right'`. The optional _padchar_ argument (a string of length 1) indicates which character should be used to pad the text. By default the string is padded with whitespace.

```javascript
dl.pad('hi', 5, 'right');   // 'hi   '
dl.pad('hi', 5, 'left');    // '   hi'
dl.pad('hi', 5, 'center');  // ' hi  '
dl.pad('hi', 5, null, '!'); // 'hi!!!'
```

<a name="dl_truncate" href="Utilities#dl_truncate">#</a>
dl.<b>truncate</b>(<i>string</i>, <i>length</i>[, <i>position</i>, <i>word</i>, <i>ellipsis</i>])

Truncate _string_ such that it is no more than _length_ characters long. The optional argument _position_ indicates if the string should be truncated (have text removed) from the `'left'`, `'right'` or `'center'`. If `true`, the _word_ argument indicates that the method should attempt to truncate to word boundaries, even if this results in a string shorter than _length_. The _ellipsis_ argument indicates the string that should be used for missing text; the default is `…` (Unicode U+2606).

```javascript
dl.truncate('123456789', 5, 'right');   // '1234…'
dl.truncate('123456789', 5, 'left');    // '…6789'
dl.truncate('123456789', 5, 'center');  // '12…89'
```

<a name="dl_template" href="Utilities#dl_template">#</a>
dl.<b>template</b>(<i>text</i>)

Generates and returns a string template function for data objects. The input argument _text_ provides a string template. Within the template, variables may be included as `{{foo}}`, which is later replaced with the `foo` property of an input data object.

In addition, template variables support a number of filters for text transformation. Filters are specified within a template variable using a pipe-delimited syntax (`{{property | filter1 | filter2 }}`). Some filters may take one or more arguments (`{{property | filter:arg1,arg2 }}`). The available filters are:
- _length_ - return the length of a string.
- _lower_ - maps a string to lowercase (calls `String.toLowerCase()`).
- _upper_ - maps a string to uppercase (calls `String.toUpperCase()`).
- _lower-locale_ - maps a string to lowercase (calls `String.toLocaleLowerCase()`).
- _upper-locale_ - maps a string to uppercase (calls `String.toLocaleUpperCase()`).
- _trim_ - remove whitespace at the beginning and end of a string (calls `String.trim()`).
- _left:n_ - returns the _n_ left-most characters of a string.
- _right:n_ - returns the _n_ right-most characters of a string.
- _mid:n_ - returns the _n_ central characters of a string.
- _slice:a,b_ - returns a substring according to `String.slice(a, b)`.
- _pad:n,pos_ - pads the string with whitespace using [dl.pad](#dl_pad) using the provided length (_n_) and optional position argument (_pos_).
- _truncate:n,pos_ - truncates the string using [dl.truncate](#dl_truncate) with the provided length (_n_) and an optional position argument (_pos_).
- _number:fmt_ - formats the string as a number using the provided format (_fmt_) string. The filter uses [D3's formatting utilities](https://github.com/mbostock/d3/wiki/Formatting) and accepts a valid D3 number format pattern.
- _time:fmt_ - formats the string as a date/time using the provided format (_fmt_) string. The filter uses [D3's time formatting utilities](https://github.com/mbostock/d3/wiki/Time-Formatting) and accepts a valid D3 time format pattern.

```javascript
var t = dl.template("Hi {{name}}, the day is {{stamp|time:'%A'}}.");
t({name: "Avery", stamp: new Date(2015, 4, 1)}); // Hi Avery, the day is Friday.
```

<a name="Misc"></a>
### Miscellaneous

<a name="dl_identity" href="Utilities#dl_identity">#</a>
dl.<b>identity</b>(<i>value</i>)

An identity function that simply returns the input _value_.

<a name="dl_length" href="Utilities#dl_length">#</a>
dl.<b>length</b>(<i>value</i>)

Helper function that returns the length of a String or Array _value_.

<a name="dl_true" href="Utilities#dl_true">#</a>
dl.<b>true</b>()

Helper function that simply returns the value `true`.

<a name="dl_false" href="Utilities#dl_false">#</a>
dl.<b>false</b>()

Helper function that simply returns the value `false`.