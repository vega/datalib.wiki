> [Wiki](Home) ▸ [[API Reference]] ▸ **Formatting**

## String Formatting

<a name="Templates"></a>
### Templates

<a name="dl_template" href="Formatting#dl_template">#</a>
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
- _number:fmt_ - formats the string as a number using the provided format (_fmt_) string. The filter uses [d3-format's formatting utilities](https://github.com/d3/d3-format/) and accepts a valid D3 number format pattern. Note that the format string must be quoted (e.g., `',.2f'`).
- _time:fmt_ - formats the string as a local datetime using the provided format (_fmt_) string. The filter uses [d3-time-format's time formatting utilities](https://github.com/d3/d3-time-format/) and accepts a valid D3 time format pattern. Note that the format string must be quoted (e.g., `'%A'`).
- _time-utc:fmt_ - formats the string as a [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) datetime using the provided format (_fmt_) string. The filter uses [d3-time-format's time formatting utilities](https://github.com/mbostock/d3/wiki/Time-Formatting) and accepts a valid D3 time format pattern. Note that the format string must be quoted (e.g., `'%A'`).
- _month_ - formats an integer month value as a month name (O -> 'January', ..., 11 -> 'December').
- _month-abbrev_ - formats an integer month value as an abbreviated month name (O -> 'Jan', ..., 11 -> 'Dec').
- _day_ - formats an integer day of week value as day name (O -> 'Sunday', ..., 6 -> 'Saturday').
- _day-abbrev_ - formats an integer day of week value as an abbreviated day name (O -> 'Sun', ..., 6 -> 'Sat').

```javascript
var t = dl.template("Hi {{name}}, the day is {{stamp|time:'%A'}}.");
t({name: "Avery", stamp: new Date(2015, 4, 1)}); // Hi Avery, the day is Friday.
```

<a name="Format_Values"></a>
### Format Values

Datalib provides a variety of methods for formatting numerical and datetime values. Under the hood, datalib uses the excellent [d3-format](https://github.com/d3/d3-format) and [d3-time-format](https://github.com/d3/d3-time-format) modules.

<a name="dl_format_number" href="Formatting#dl_format_number">#</a>
dl.format.<b>number</b>(<i>specifier</i>)

Format numerical values. Returns a new format function for the given string _specifier_. The returned function takes a number as the only argument, and returns a string representing the formatted number. The general form of a specifier is: `[​[fill]align][sign][symbol][0][width][,][.precision][type]`. For more details, see the documentation for d3-format's [locale.format](https://github.com/d3/d3-format#locale_format) method.

<a name="dl_format_numberPrefix" href="Formatting#dl_format_numberPrefix">#</a>
dl.format.<b>numberPrefix</b>(<i>specifier</i>, <i>value</i>)

Format numerical values according to an [SI prefix](https://en.wikipedia.org/wiki/Metric_prefix#List_of_SI_prefixes). Similar to [dl.format.number](Formatting#dl_format_number), except the returned function will convert values to the units of the appropriate SI prefix for the specified numeric reference _value_ before formatting in fixed point notation. For more details, see the documentation for d3-format's [locale.formatPrefix](https://github.com/d3/d3-format#locale_formatPrefix) method.

<a name="dl_format_time" href="Formatting#dl_format_time">#</a>
dl.format.<b>time</b>(<i>format</i>)

Format datetime values in the local timezone. Returns a new datetime [format function](https://github.com/d3/d3-time-format#_format) for the given string specifier. For more details, see the documentation for d3-time-format's [locale.format](https://github.com/d3/d3-time-format#locale_format) method.

<a name="dl_format_utc" href="Formatting#dl_format_utc">#</a>
dl.format.<b>utc</b>(<i>utc</i>)

Format datetime values in [Coordinated Universal Time (UTC)](https://en.wikipedia.org/wiki/Coordinated_Universal_Time).  Returns a new datetime [format function](https://github.com/d3/d3-time-format#_format) for the given string specifier. For more details, see the documentation for d3-time-format's [locale.utcFormat](https://github.com/d3/d3-time-format#locale_utcFormat) method.

<a name="Auto_Format_Values"></a>
### Auto-Format Values

<a name="dl_format_auto_number" href="Formatting#dl_format_auto_number">#</a>
dl.format.auto.<b>number</b>([<i>specifier</i>])

Automatically format numerical values. Returns a formatting function that automatically determines the precision of the printed numbers by removing trailing zeros. An optional [d3-format](https://github.com/d3/d3-format#locale_format) _specifier_ string can be used to refine the formatting type and style. By default, decimal formatting with thousands grouping (format string `','`) is used.

```javascript
var f1 = dl.format.auto.number();
f1(100) // -> '100'
f1(0.1*3) // -> '0.3'
f1(1.234560e3) // -> '1,234.56'

var f2 = dl.format.auto.number('s'); // use SI units
f2(100) // -> '100'
f2(0.1*3) // -> '300m'
f2(1.23e3) // -> '1.23k'
```

<a name="dl_format_auto_linear" href="Formatting#dl_format_auto_linear">#</a>
dl.format.auto.<b>linear</b>(<i>domain</i>, [<i>tickCount</i>, <i>specifier</i>])

Automatically format a linear range of numbers using shared units. Returns a formatting function useful for printing numbers in a consistent format along a linear chart axis. The _domain_ argument is an array that should contain the minimum and maximum values of the linear range at the first and last array indices. The optional _tickCount_ argument indicates the desired number of labels (tick marks) along the range (default 10). Finally, the optional _specifier_ argument can be used to refine the formatting type and style.

<a name="dl_format_auto_time" href="Formatting#dl_format_auto_time">#</a>
dl.format.auto.<b>time</b>()

Automatically format local datetime values in manner useful for labeling timelines or chart axes. Returns a formatting function that automatically adjusts the format based on the time units. Datetime values falling on a specific time unit boundary (year, month, day, etc) will print the value of the corresponding time unit.

```javascript
var f = dl.format.auto.time();
f(new Date(2000, 0, 1) -> '2000'
f(new Date(2000, 1, 1) -> 'February'
f(new Date(2000, 1, 2) -> 'Wed 02'
```

<a name="dl_format_auto_utc" href="Formatting#dl_format_auto_utc">#</a>
dl.format.auto.<b>utc</b>()

Automatically format [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) datetime values. This method is identical to [dl.format.auto.time](Formatting#dl_auto_format_time), except that it uses UTC time values.

<a name="Format_Tables"></a>
### Format Tables

<a name="dl_format_table" href="Formatting#dl_format_table">#</a>
dl.format.<b>table</b>(<i>data</i>[, <i>options</i>])

Create a formatted print string for table _data_, suitable for console printing.

The _options_ hash may contain the following entries:
- _separator_: The string to use to separate adjacent fields in a record. The default is a single space `' '`.
- _minwidth_: The minimum width (in characters) allocated to field names. The default is 8 characters. If the values in a field never result in a string longer than _minwidth_ characters, the field name will be truncated. If both the value strings and field name are less than _minwidth_ then the resulting printed column may be narrower than _minwidth_ characters.
- _maxwidth_: The maximum width (in characters) allocated to a printed column. The default is 15 characters. If either the value strings or field name exceed this length, they will be truncated.
_ _start_: The row index at which to start printing the table. The default is 0.
_ _limit_: The number of rows to print, or -1 for all rows. The default is -1.

```javascript
var data = dl.csv('data/stocks.csv'); // import csv file

// print the full table to the console
console.log(dl.format.table(data)); 

// print the full table, with a maximum of 10 characters per column
console.log(dl.format.table(data, {maxwidth:10})); 

// print 100 rows, starting at row 50
console.log(dl.format.table(data, {start:50, limit:100})); 
```

<a name="dl_format_summary" href="Formatting#dl_format_summary">#</a>
dl.format.<b>summary</b>(<i>summary</i>)

Create a formatted print string for a set of _summary_ profiles generated using [dl.summary](Statistics#dl_summary), suitable for console printing. If the _summary_ argument was **not** generated by dl.summary, this method will treat the input as a data table and invoke dl.summary internally prior to creating the print string.

```javascript
var data = dl.csv('data/stocks.csv'); // import csv file

// generate summary profiles, then print to console
var sum = dl.summary(data);
console.log(dl.format.summary(sum));

// prints the same result as above, but invokes dl.summary internally
console.log(dl.format.summary(data));
```

<a name="Locales"></a>
### Locales

Datalib supports changing the formatting options to match conventions in various parts of the world. The default locale for both number and datetime formatting is American English ('en-US'). The locale methods allow one to change this to other languages and regions.

<a name="dl_format_locale" href="Formatting#dl_locale">#</a>
dl.format.<b>locale</b>(<i>locale</i>)

Set the locale for number and datetime formatting. The _locale_ format input is a (case-insensitive) locale string of the form "en-US", "de-DE", "zh-CN", etc. For a list of supported locales, see either the [d3-format](https://github.com/d3/d3-format#locale) or [d3-time-format](https://github.com/d3/d3-time-format#locale) locale documentation.

```javascript
dl.format.locale('de-DE'); // set to German locale formatting
dl.format.number('$,.2f')(1200.37); // -> '1.200,37 €'
dl.format.time('%b %Y')(new Date(2000,9)); // -> 'Okt 2000'
```
<a name="dl_format_numberLocale" href="Formatting#dl_numberLocale">#</a>
dl.format.<b>numberLocale</b>(<i>locale</i>)

Set the locale for number formatting. The _locale_ format input can either be a (case-insensitive) locale string of the form "en-US", "de-DE", "zh-CN", etc, or a [d3-format locale object](https://github.com/d3/d3-format#locale). For a list of supported locales, see the [d3-format documentation](https://github.com/d3/d3-format#locale).

<a name="dl_format_timeLocale" href="Formatting#dl_timeLocale">#</a>
dl.format.<b>timeLocale</b>(<i>locale</i>)

Set the locale for datetime formatting. The _locale_ format input can either be a (case-insensitive) locale string of the form "en-US", "de-DE", "zh-CN", etc, or a [d3-time-format locale object](https://github.com/d3/d3-time-format#locale). For a list of supported locales, see the [d3-time-format documentation](https://github.com/d3/d3-time-format#locale).