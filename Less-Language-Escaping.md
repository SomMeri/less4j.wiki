Some browsers accept additional proprietary non-standard non-css syntax on top of the usual css. Less is build on top of standard css and therefore may not recognize it. You may also need to put an otherwise non-parseable value inside the variable - so you can use it to dynamically build selector or other css part during compilation time.

Escaping allows you to use any arbitrary string as property value, variable value or as a selector. You can use it to add browser specific features into less. As an additional bonus, you can use it if you need to dynamically build selectors. Dynamic selector building is somewhat limited, but powerful enough to be useful occasionally.

First sub-chapter describes escaping inside property values and second sub-chapter is about selectors escaping. The last one lists all kinds of things that are tempting, but NOT supported.

## Property Values
Use either `~"whatever"` or `~'whatever'` syntax to escape property values. Anything between quotes is placed into final css as is with almost no changes. The "as is" rule has one exception: string interpolation works with the usual `@{variableName}` syntax.

Sample input:
<pre><code>@variable: "dynamic";
h1 {
  margin: 1 ~"2 2" 3;
  padding: ~'ms:special.syntax()';
  text: ~'@{variable}';
}</code></pre>

compiles into:
<pre><code>h1 {
  margin: 1 2 2 3;
  padding: ms:special.syntax();
  text: dynamic;
}</code></pre>

## Variables 
You can use escaping to put value inside a variable. Use the same escaping syntax as for property values: `@escapedVariable: ~".whatever";`. 

## Selectors
WARNING: selectors escaping has been added into less.js-1.3.0 and deprecated soon after https://github.com/cloudhead/less.js/issues/36. The alternative syntax have not been ported yet. This chapter describes the old syntax which is currently implemented in less4j.

Use either `(~"whatever")` or `(~'whatever')` syntax to escape selectors. As it was with property values, anything between quotes is placed into final css as is with almost no changes. The "as is" rule has one exception: string interpolation works with the usual `@{variableName}` syntax.

Selector escaping has to be used for the whole selector. You can not escape only part of it. However, ruleset with multiple selectors can use both escaped and non-escaped selectors.

Sample input:
<pre><code>// escaped selector
(~"escaped-selector") {
  margin: 2 2 2 2;
}

// interpolation inside selector
@variable: "variable value";
(~'@{variable}') {
  padding: 2 2 2 2;
}

// multiple selectors
(~".escaped"), .normal, (~".another-escaped") {
  padding: 2 2 2 2;
}
</code></pre>

compiles into:
<pre><code>escaped-selector {
  margin: 2 2 2 2;
}
variable value {
  padding: 2 2 2 2;
}
.escaped,
.normal,
.another-escaped {
  padding: 2 2 2 2;
}
</code></pre>

## What Is Not Supported
This part lists all kinds of things that NOT supported. Non of following snippets work.

Escaping does NOT allow operations:
<pre><code>.operation {
  margin: ~"2" + 2; // syntax error
}
</code></pre>

Only property value can be escaped, nothing else:
<pre><code>#propertyName {
  ~"margin: 2 2 2 2"; // syntax error
  ~"margin": 2; // syntax error
}
</code></pre>

Whole selector must be escaped:
<pre><code>(~"h1") h2 { // syntax error
  margin: 2;
}
</code></pre>

You can NOT escape mixins names:
<pre><code>(~".mixin")() { // syntax error
  margin: 2;
}
</code></pre>

Escaped rulesets can NOT be used as mixins:
<pre><code>(~".mixin") {
  margin: 2;
}
#nope {
  .mixin(); // syntax error
}
</code></pre>

