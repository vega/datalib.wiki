> [Wiki](Home) ▸ **Examples**

A wiki page for potentially helpful usage examples. 

## Finding Related Variables using Mutual Information

```javascript
// runnable in the console at http://uwdata.github.io/datalib/

// load cars data set
var cars = dl.json('data/cars.json');

// extract variable names from the first record
// filter out high-cardinality string fields
var fields = dl.keys(cars[0]).filter(function(f) {
  return dl.type(cars, f) !== 'string' || dl.count.distinct(cars, f) < 20;
});

// generate binning functions for each variable
// we will be naive for now and use automatically-chosen bins
// this chooses binning schemes for numeric and date-typed data
// string-typed data will be returned as-is
var b = fields.map(function(f) { return dl.$bin(cars, f); });

var pairs = [];
for (var i=0; i<b.length; ++i) {
  for (var j=i+1; j<b.length; ++j) {
    // extract names of binned variables
    var name_i = dl.name(b[i]);
    var name_j = dl.name(b[j]);

    // compute binned counts for joint distribution
    var cnt = dl.groupby(b[i], b[j]).count().execute(cars);

    // compute mutual information distance between binned variables
    var d = dl.mutual.dist(cnt, name_i, name_j, 'count');

    // collect results
    pairs.push({var1: name_i, var2: name_j, dist: d});
  }
}

// sort variable pairs from smallest to largest distance
pairs.sort(dl.comparator('+dist'));

// examine top 10 related variables
console.log(dl.print.table(pairs, {limit: 10}));
```