Use `@{variable}` syntax inside string to use variable value. If variable `variable` exists, the expression is replaced by variable value. If parentheses does not contain valid variable name, the expression is left as it is. 

This feature is called string interpolation.

Sample input:
<pre><code>@variable: 32;
#stringInterpolation {
  text: "@{variable} @{not a variable name}";
}
</code></pre>

Compiled css:
<pre><code>#stringInterpolation {
  text: "32 @{not a variable name}";
}
</code></pre>

Note: less4j and less.js behave differently if parentheses contains valid variable name, but such variable does not exist. Less4j leaves the expression as it is and less.js throws an exception.

## Nested Interpolation
If referenced variable contains another string, that string is interpolated just before being used:
<pre><code>@final: "outer scope";
@interpolated: "@{final}";
@reference: "@{interpolated}";
#workingChain {
  @final: "inner scope";
  text: "@{reference}";
}
</code></pre>

Compiled css:
<pre><code>#workingChain {
  text: "inner scope";
}
</code></pre>

Only referenced variable value is interpolated, not the whole interpolated string:

<pre><code>#faultyChain {
  @bbb: "ccc";
  @aaa: "bbb";
  text: "@{@{aaa}}"; // will print text: "@{bbb}";
}

#anotherTrick {
  @bbb: "ccc";
  @aaa: "@{";
  text: "@{aaa}bbb}"; // will print text: "@{bbb}";
}
</code></pre>

Compiled result:
<pre><code>#faultyChain {
  text: "@{bbb}";
}
#anotherTrick {
  text: "@{bbb}";
}
</code></pre>

## Named and Shorthand Colors
Both named and shorthand colors are converted into their hex codes before being printed:

<pre><code>#nonString {
  @namedColor: green; 
  named: "@{namedColor}";
  @shorthandColor: #123; 
  shorthand: "@{shorthandColor}";
}
</code></pre>

Compiled result:
<pre><code>#nonString {
  named: "#008000";
  shorthand: "#112233";
}
</code></pre>