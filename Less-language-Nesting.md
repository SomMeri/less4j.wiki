A ruleset can be written inside another ruleset. The compiler then removes inner ruleset, places it right after the outer ruleset and combines their selectors together. This helps to avoid repetition whenever style sheet contains multiple rulesets with similar selectors. Common part is placed into the outer ruleset while each nested ruleset can add its own parts.

Nested ruleset can use all variables and mixins defined in the outer one, but it will not contain outer selector css properties.

## Simplest Case
Unless specified otherwise, inner and outer selectors are combined with the descendant combiner:
<pre><code>h1 {
&nbsp;&nbsp;padding: 2 2 2 2;
&nbsp;&nbsp;p {
&nbsp;&nbsp;&nbsp;&nbsp;margin: 3 3 3 3;
&nbsp;&nbsp;}
}
</code></pre>

Output:
<pre><code>h1 {
&nbsp;&nbsp;padding: 2 2 2 2;
}
h1 p {
&nbsp;&nbsp;margin: 3 3 3 3;
}
</code></pre>

## Multiple Selectors
All nested selectors are considered to be descendants of all outer selectors:
<pre><code>h1, h2 {
&nbsp;&nbsp;padding: 2 2 2 2;
&nbsp;&nbsp;:nested, p {
&nbsp;&nbsp;&nbsp;&nbsp;margin: 3 3 3 3;
&nbsp;&nbsp;}
}
</code></pre>

Output:
<pre><code>h1, h2 {
&nbsp;&nbsp;padding: 2 2 2 2;
}
h1 :nested, h2 :nested, h1 p, h2 p {
&nbsp;&nbsp;margin: 3 3 3 3;
}
</code></pre>

Nested ruleset can use all variables and mixins defined inside the outer one:
<pre><code>@scope: 1;
h1, h2 {
&nbsp;&nbsp;scope: @scope;
&nbsp;&nbsp;:nested, p {
&nbsp;&nbsp;&nbsp;&nbsp;scope: @scope;
&nbsp;&nbsp;}
&nbsp;&nbsp;@scope: 2;
}
</code></pre>

Output:
<pre><code>h1, h2 {
&nbsp;&nbsp;padding: 2;
}
h1 :nested, h2 :nested, h1 p, h2 p {
&nbsp;&nbsp;margin: 2;
}
</code></pre>

## Joining Combiner
Prefix nested selector by and css combiner to override default "descendant" behavior:
<pre><code>h1, h2 {
&nbsp;&nbsp;padding: 2 2 2 2;
&nbsp;&nbsp;+ :nested, >p {
&nbsp;&nbsp;&nbsp;&nbsp;margin: 3 3 3 3;
&nbsp;&nbsp;}
}
</code></pre>

Output:
<pre><code>h1, h2 {
&nbsp;&nbsp;padding: 2 2 2 2;
}
h1 + :nested, h2 + :nested, h1 > p, h2 > p {
&nbsp;&nbsp;margin: 3 3 3 3;
}
</code></pre>

## Appender
Use appender `&` to override the default "outer selector comes first" behavior. Appender can be placed anywhere inside the nested selector and each nested selector can contain multiple appenders. The compilation replaces it with all outer selectors. Both combinators and whitespaces before and after the appender are respected. 

### Appender in the Middle
Appender is replaced by all outer selectors:
<pre><code>:first, :second {
&nbsp;&nbsp;padding: 2 2 2 2;
&nbsp;&nbsp;h1&:hover, h2 & :visit {
&nbsp;&nbsp;&nbsp;&nbsp;margin: 3 3 3 3;
&nbsp;&nbsp;}
}
</code></pre>

Output:
<pre><code>:first,
:second {
&nbsp;&nbsp;padding: 2 2 2 2;
}
h1:first:hover,
h1:second:hover,
h2 :first :visit,
h2 :second :visit {
&nbsp;&nbsp;margin: 3 3 3 3;
}
</code></pre>

### Multiple Appenders
Multiple appenders generate all combinations of outer selectors:
<pre><code>:first, :second {
&nbsp;&nbsp;padding: 2 2 2 2;
&nbsp;&nbsp;h1&:hover& {
&nbsp;&nbsp;&nbsp;&nbsp;margin: 3 3 3 3;
&nbsp;&nbsp;}
}
</code></pre>

Output:
<pre><code>:first,
:second {
&nbsp;&nbsp;padding: 2 2 2 2;
}
h1:first:hover:first,
h1:first:hover:second,
h1:second:hover:first,
h1:second:hover:second {
&nbsp;&nbsp;margin: 3 3 3 3;
}
</code></pre>

### Deep Nesting
Nested rules can go arbitrary deep:
<pre><code>h1 {
&nbsp;&nbsp;padding: 2 2 2 2;
&nbsp;&nbsp;p {
&nbsp;&nbsp;&nbsp;&nbsp;margin: 3 3 3 3;
&nbsp;&nbsp;&nbsp;&nbsp;&:hover {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;width: 2;
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;}
}
</code></pre>

Output:
<pre><code>h1 {
&nbsp;&nbsp;padding: 2 2 2 2;
}
h1 p {
&nbsp;&nbsp;margin: 3 3 3 3;
}
h1 p:hover {
&nbsp;&nbsp;width: 2;
}
</code></pre>

### Combinators and Whitespaces
Both combinators and whitespaces before and after the appender are respected:
<pre><code>h1, h2 {
&nbsp;&nbsp;padding: 2 2 2 2;
&nbsp;&nbsp;&:direct, & + :child, & :descendant {
&nbsp;&nbsp;&nbsp;&nbsp;margin: 3 3 3 3;
&nbsp;&nbsp;}
}
:first, :second {
&nbsp;&nbsp;padding: 2 2 2 2;
&nbsp;&nbsp;descendant &, child + &, direct& {
&nbsp;&nbsp;&nbsp;&nbsp;margin: 3 3 3 3;
&nbsp;&nbsp;}
}
</code></pre>

Output:
<pre><code>h1, h2 {
&nbsp;&nbsp;padding: 2 2 2 2;
}
h1:direct, h2:direct,
h1 + :child, h2 + :child,
h1 :descendant, h2 :descendant {
&nbsp;&nbsp;margin: 3 3 3 3;
}
:first, :second {
&nbsp;&nbsp;padding: 2 2 2 2;
}
descendant :first, descendant :second,
child + :first, child + :second,
direct:first, direct:second {
&nbsp;&nbsp;margin: 3 3 3 3;
}
</code></pre>

### Combinator Conflict
In case of conflict, the inner selector combinator wins:
<pre><code>> h1 {
&nbsp;&nbsp;name + & {
&nbsp;&nbsp;&nbsp;&nbsp;declaration: 1 2;
&nbsp;&nbsp;}
}
</code></pre>

Output:
<pre><code>name + h1 {
&nbsp;&nbsp;declaration: 1 2;
}
</code></pre>
