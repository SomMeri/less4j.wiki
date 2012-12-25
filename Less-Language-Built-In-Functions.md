Functions names are case sensitive, you have to use lower case letters. 

# Strings
A list of supported strings and escaping functions ported into less4j.

## Escape
The escape function `escape(string)` takes string as an argument and converts it into URI. Most special characters are encoded it into their UTF-8 `%xx`format. However, the function does not encode characters that might be legitimately used in URI e.g., `,/?@&+'~!$`. Space is encoded as `%20`.

Example: `escape("question: ?")` returns `question%3A%20?`;

Function behavior on non-string parameters is not defined. In practice, color arguments returns `undefined` and all other kinds of arguments are returned back as their are.

## E
The e function `e(string)` is very similar to [values escaping](https://github.com/SomMeri/less4j/wiki/Less-Language-Escaping). It takes string as a parameter and return it as is, but without quotes. Only strings, escaped values and numbers are allowed as parameters. Anything else returns an error.

Examples:

* `declaration: e("question: ?");` compiles into `declaration: question: ?;`
* `declaration: e("question: ?");` compiles into `declaration: question: ?;`
* `declaration: e(11+22);` compiles into `declaration: 33;`

## Format
The format function `%("format", arguments ...)` formats a string. The first argument is string with placeholders. Remaining arguments contain expressions that are going to replace placeholders. All placeholders start with percentage symbol `%` followed by letter `s`,`S`,`d`,`D`,`a`, or `A`. If you need to print the percentage symbol, escape it by another percentage `%%`.

Use uppercase placeholders if you need to escape special characters into their utf-8 escape codes. 
The function escapes all special characters except `()'~!`. Space is encoded as `%20`. Lowercase placeholders leave special characters as they are. 

Placeholders:
* d, D, a, A - can be replaced by any kind of argument (color, number, escaped value, expression, ...). If you use them in combination with string, the whole string will be used - including its quotes. However, the quotes are placed into the string as they are, they are not escaped by "/" nor anything similar.
* s, S - can be replaced by any kind of argument except color. If you use them in combination with string, only the string value will be used - string quotes are omitted.

Sample input:
<pre><code>#format {
  format-a-d: %("repetitions: %a file: %d", 1 + 2, "directory/file.less");
  format-a-d-upper: %('repetitions: %A file: %D', 1 + 2, "directory/file.less");
  format-s: %("repetitions: %s file: %s", 1 + 2, "directory/file.less");
  format-s-upper: %('repetitions: %S file: %S', 1 + 2, "directory/file.less");
}
</code></pre>

compiles into:
<pre><code>#format {
  format-a-d: "repetitions: 3 file: "directory/file.less"";
  format-a-d-upper: "repetitions: 3 file: %22directory%2Ffile.less%22";
  format-s: "repetitions: 3 file: directory/file.less";
  format-s-upper: "repetitions: 3 file: directory%2Ffile.less";
}
</code></pre>

Note: the function always returns double quoted string. However, the first argument of the format function can use any type of quotes and can represent also escaped value.
 
# Math
Less contains four built-in math functions: percentage, round, ceil, floor. 

## Percentage
The function `percentage(number)` converts doubles into their corresponding percentage values. The parameter is multiplied by 100 and its units are changed into %. For example, the input 0 is converted to 0%, 0.3 is converted to 30% and so on. If the parameter is a string, the function attempts to convert it into a number first. If it does not succeed or a parameter is neither a number nor a string, the function returns `NaN%` and produces a warning.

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

## Round
The function `round(number)` returns the closest integer to the argument. If it is a tie, the function rounds up. Units are are left as they are. If the parameter is not a number, the function reports an error. 

Sample input:
<pre><code>#round {
  padding1: round(0.3);
  padding2: round(1.5%); 
  padding3: round(2.9px);
}
</code></pre>

compiles into:
<pre><code>#round {
  padding1: 0;
  padding2: 2%;
  padding3: 3px;
}
</code></pre>

Returns the closest long to the argument, with ties rounding up. 
## Floor
The function `floor(number)` returns the closest integer value lower then the argument. Units are are left as they are. If the parameter is not a number, the function reports an error. 

Sample input:
<pre><code>#floor {
  padding1: floor(0.8);
  padding2: floor(1.5%); 
  padding3: floor(2.9px);
}
</code></pre>

compiles into:
<pre><code>#floor {
  padding1: 0;
  padding2: 1%;
  padding3: 2px;
}
</code></pre>

## Ceil
The function `ceil(number)` returns the closest integer value higher then the argument. Units are are left as they are. If the parameter is not a number, the function reports an error. 

Sample input:
<pre><code>#ceil {
  padding1: ceil(0.8);
  padding2: ceil(1.5%); 
  padding3: ceil(2.9px);
}
</code></pre>

compiles into:
<pre><code>#ceil {
  padding1: 1;
  padding2: 2%;
  padding3: 3px;
}
</code></pre>