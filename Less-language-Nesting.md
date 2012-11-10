A ruleset can be nested into another ruleset. Outer ruleset is then compiled as usually, nested rulesets make no difference to it. However, selectors of the nested ruleset are combined with outer selectors. This helps to avoid repetition whenever style sheet contains multiple rulesets with similar selectors. Common part is placed into the outer ruleset while each nested ruleset can add its own parts.

Nested ruleset can use all variables and mixins defined in the outer one, but it will not contain outer selector css properties.

## Default Combination
Unless specified otherwise, all nested selectors are considered to be descendants of all outer selectors:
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