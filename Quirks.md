## Operations and Negative Numbers

## Triple Variables Indirection
Triple variables indirection does not work. E.g. this is NOT syntactically correct:
<pre><code>.variable-names {
    @var: 'hello';
    @almostthere: 'var';
    @name: 'almostthere';
    name1: @@almostthere;
    name: @@@name;
}</code></pre>

The last line throws the exception. On the other hand, this is OK:
<pre><code>.variable-names {
    @var: 'hello';
    @almostthere: 'var';
    @name: 'almostthere';
    name1: @@almostthere;
}</code></pre>

and compiles into:
<pre><code>.variable-names {
    name1: 'hello';
}</code></pre>

## Order of Media Statements
Less.js reorders statements in @media. It prints declarations first and rulesets second. The last declaration does not have a new line, following ruleset starts at the same line.