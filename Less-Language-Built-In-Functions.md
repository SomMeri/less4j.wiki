Less contains four built-in math functions:

* percentage,
* round,
* ceil,
* floor.

Functions names are case sensitive. TODO if the function with some name does not exists ...

## Percentage
Percentage converts numbers into their corresponding percentage values. The number is multiplied by 100 and its units are changed into %. If the parameter is a string, the function attempts to convert it into a number first. If it does not succeed or a parameter is neither a number nor a string, a value `NaN%` is returned.

If the value `NaN%` is about to be returned, less4j produces a warning.

Sample input:
<pre><code>#percentage {
  padding1: percentage(something); // NaN%;
  padding2: percentage("invalid"); // NaN%;
  padding3: percentage("0.5");  // 50%
  padding4: percentage(0.3); // 30%
  padding5: percentage(1%); // 100%
  padding6: percentage(1px); // 100%
  padding7: percentage(1+0.3); // 130%
}</code></pre>

compiles into:
<pre><code>#percentage {
  padding1: NaN%;
  padding2: NaN%;
  padding3: 50%;
  padding4: 30%;
  padding5: 100%;
  padding6: 100%;
  padding7: 130%;
}</code></pre>





