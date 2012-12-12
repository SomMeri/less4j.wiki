Some browsers accept additional proprietary non-standard non-css syntax on top of the usual css. Less is build on top of standard css and therefore may not recognize it. Escaping allows you to use any arbitrary string inside a property value or to as a selector. You can use it to add browser specific features into less. As an additional bonus, you can use it if you need to dynamically build selectors. Dynamic selector building is somewhat limited, but powerful enough to be useful occasionally.

First sub-chapter describes escaping inside property values and second sub-chapter is about selectors escaping. The last one lists all kinds of things that are tempting, but NOT supported.

## Property Values
TODO

Note: you can use escaping to put a value inside a variable. `@escapedVariable: ~"whatever";` is allowed, but has no apparent advantage.

## Selectors
TODO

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

