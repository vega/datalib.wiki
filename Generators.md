> [Wiki](Home) ▸ [[API Reference]] ▸ **Generators**

## Data Generators and Distributions

<a name="dl_zeros" href="Generators#dl_zeros">#</a>
dl.<b>zeros</b>(<i>length</i>)

Generate an array of zeros, with the given integer _length_.

```javascript
dl.zeros(5); // returns [0, 0, 0, 0, 0]
```

<a name="dl_repeat" href="Generators#dl_repeat">#</a>
dl.<b>repeat</b>(<i>value</i>, <i>length</i>)

Generate an array consisting of a single _value_ repeated _length_ times.

```javascript
dl.repeat(1, 5);   // returns [1, 1, 1, 1, 1]
dl.repeat('a', 5); // returns ['a', 'a', 'a', 'a', 'a']
```

<a name="dl_range" href="Generators#dl_range">#</a>
dl.<b>range</b>([<i>start</i>, ]<i>stop</i>[, <i>step</i>])

Generates an array containing an arithmetic progression, similar to the Python built-in [range](http://docs.python.org/library/functions.html#range). This method is often used to iterate over a sequence of numeric or integer values, such as the indexes into an array. Unlike the Python version, the arguments are not required to be integers, though the results are more predictable if they are due to floating point precision. If _step_ is omitted, it defaults to 1. If _start_ is omitted, it defaults to 0. The _stop_ value is not included in the result. The full form returns an array of numbers [_start_, _start_ + _step_, _start_ + 2 \* _step_, …]. If _step_ is positive, the last element is the largest _start_ + _i_ \* _step_ less than _stop_; if _step_ is negative, the last element is the smallest _start_ + _i_ \* _step_ greater than _stop_. If the returned array would contain an infinite number of values, an error is thrown rather than causing an infinite loop.

<a name="dl_random_bootstrap" href="Generators#dl_random_bootstrap">#</a>
dl.random.<b>bootstrap</b>(<i>domain</i>[, <i>smooth</i>])

Creates a bootstrap sampler, which uniformly pulls samples with replacement from the input _domain_ (an array of values). The optional _smooth_ parameter specifies the standard deviation of normally-distributed random noise to add to each bootstrapped sample (default 0). The invalid values `null`, `undefined` and `NaN` will be removed from the domain prior to sampling.

The return value is a zero-argument function that returns random samples. In addition, the returned function has a **samples** functions available as a bound property:

- bootstrap.<b>samples</b>(<i>length</i>) - accepts a single _length_ argument and returns an array of samples.

```javascript
var bs = dl.random.bootstrap([1,2,3]);
bs(); // samples with replacement from the set {1, 2, 3}
bs.samples(100); // returns an array of 100 bootstrapped samples
```

<a name="dl_random_uniform" href="Generators#dl_random_uniform">#</a>
dl.random.<b>uniform</b>([<i>min</i>, <i>max</i>])

Models a random variable with a uniform distribution. The _min_ and _max_ arguments determine the range of the distribution, specifically [_min_, _max_). If one argument is provided, it is treated as _max_, and _min_ defaults to zero. If no arguments are provided, the range [0, 1) is used.

The return value is a zero-argument function that returns random numbers. In addition, the returned function has a number of functions available as bound properties:

- uniform.<b>samples</b>(<i>length</i>) - accepts a single _length_ argument and returns an array of random numbers.
- uniform.<b>pdf</b>(<i>value</i>) - evaluates the [probability density function (pdf)](https://en.wikipedia.org/wiki/Probability_density_function) at the given _value_.
- uniform.<b>cdf</b>(<i>value</i>) - evaluates the [cumulative distribution function (cdf)](https://en.wikipedia.org/wiki/Cumulative_distribution_function) at the given _value_.
- uniform.<b>icdf</b>(<i>probability</i>) - evaluates the [inverse cumulative distribution function (icdf)](https://en.wikipedia.org/wiki/Quantile_function) at the given _probability_ value. The input should be between 0 and 1.

```javascript
var r = dl.random.uniform(1, 10);
r(); // returns a uniform sample between 1 (inclusive) and 10 (exclusive)
r.samples(100); // returns an array of 100 uniformly-distributed random numbers
r.icdf(0.5); // returns 5.5, the median of the distribution
r.cdf(5.5); // returns 0.5, indicating 5.5 is the median of the distribution
```

<a name="dl_random_integer" href="Generators#dl_random_integer">#</a>
dl.random.<b>integer</b>([<i>min</i>, ]<i>max</i>)

Generate samples from a discrete uniform distribution over integers. The _min_ and _max_ arguments determine the range over which to sample, specifically [_min_, _max_). If one argument is provided, it is treated as _max_, and _min_ defaults to zero. At least one argument must be provided.

The return value is a zero-argument function that returns random integers. In addition, the returned function has a number of functions available as bound properties:

- integer.<b>samples</b>(<i>length</i>) - accepts a single _length_ argument and returns an array of random integers.
- integer.<b>pdf</b>(<i>value</i>) - evaluates the [probability density function (pdf)](https://en.wikipedia.org/wiki/Probability_density_function) at the given _value_.
- integer.<b>cdf</b>(<i>value</i>) - evaluates the [cumulative distribution function (cdf)](https://en.wikipedia.org/wiki/Cumulative_distribution_function) at the given _value_.
- integer.<b>icdf</b>(<i>probability</i>) - evaluates the [inverse cumulative distribution function (icdf)](https://en.wikipedia.org/wiki/Quantile_function) at the given _probability_ value. The input should be between 0 and 1.

```javascript
var r = dl.random.integer(1, 5);
r(); // returns a random integer between 1 (inclusive) and 5 (exclusive)
r.samples(100); // returns an array of 100 uniformly-distributed random integers
r.icdf(0.5); // returns 2, the median of the distribution
r.cdf(2); // returns 0.5, indicating 2 is the median of the distribution
```

<a name="dl_random_normal" href="Generators#dl_random_normal">#</a>
dl.random.<b>normal</b>([<i>mean</i>, <i>stdev</i>])

Generate samples from a normal (Gaussian) distribution. The _mean_ and _stdev_ arguments specify the mean and standard deviation of the distribution. If one argument is provided, it is treated as _mean_, and _stdev_ defaults to one. If no arguments are provided, a mean of zero and a standard deviation of one are used.

The return value is a zero-argument function that returns random numbers. In addition, the returned function has a number of functions available as bound properties:

- normal.<b>samples</b>(<i>length</i>) - accepts a single _length_ argument and returns an array of random numbers.
- normal.<b>pdf</b>(<i>value</i>) - evaluates the [probability density function (pdf)](https://en.wikipedia.org/wiki/Probability_density_function) at the given _value_.
- normal.<b>cdf</b>(<i>value</i>) - evaluates the [cumulative distribution function (cdf)](https://en.wikipedia.org/wiki/Cumulative_distribution_function) at the given _value_.
- normal.<b>icdf</b>(<i>probability</i>) - evaluates the [inverse cumulative distribution function (icdf)](https://en.wikipedia.org/wiki/Quantile_function) at the given _probability_ value. The input should be between 0 and 1.

```javascript
var r = dl.random.normal(0, 5);
r(); // returns a sample from normal distribution with mean 0 and stdev 5
r.samples(100); // returns an array of 100 normally-distributed random numbers
r.icdf(0.5); // returns 0, the median of the distribution
r.cdf(0); // returns 0.5, indicating 0 is the median of the distribution
```