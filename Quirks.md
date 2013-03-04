## Mixins Parameters
Mixins parameters are either *semicolon* or *comma* separated. It is recommended to use *semicolon*. Comma as mixins parameters separator is kept only for backward compatibility. 

The symbol comma has double meaning: it can be interpreted either as a mixin parameters separator or CSS list separator. Using comma as mixin separator makes it impossible to create comma separated lists as an argument. On the other hand, if the compiler sees at least one semicolon inside a mixin call or declaration, the compiler assumes that arguments are separated by semicolons and all commas belong to css lists:

 - two arguments and each contains comma separated list: `.name(1, 2, 3; something, else)`,
 - three arguments and each contains one number: `.name(1, 2, 3)`,
 - use dummy semicolon to create mixin call with one argument containing comma separated css list: `.name(1, 2, 3;)`,
 - comma separated default value: `.name(@param1: red, blue;)`.

Note: less.js will have this feature only after 1.4.0 version comes out. Less4j already has it in currently released version.

## Expression Language aka Operations
### Parentheses
Css uses two types of expressions separators: a space (' ') and a comma (','). Comma is not allowed to be inside a parentheses e.g., this `something: (12 (13 + 10,-23));` throws compile exception.

However, space is allowed inside the parentheses and is treated the same way as a top level separator. If they contain the empty separator, the output will contain separator too. Parentheses influence the order of arithmetic operations, but the user should be careful about spaces inside them.

Related less.js discussion: https://github.com/cloudhead/less.js/issues/952

Sample input:
<pre><code>parentheses {
  something: (12 (13 + 10 -23));
}
</code></pre>

Sample output:
<pre><code>parentheses {
  something: 12 23 -23;
}
</code></pre>

Some more cases:
<pre><code>something: (12 + (13 + 10 -23)); //Compiles into 12
something: (12 * (13 + 5 -23)); //Compiles into NaN
something: (12 (13 + 5 -23) + 5);  //Compile error: Object doesn't support this property or method
</code></pre>

### Unary Operators
Only minus is allowed unary operator. Plus is not allowed. TODO this will be  probably fixed in 1.3.2

<pre><code>correct {
  margin: 3;
}
wrong {
  margin: +3;
  something: 12 +(10-23);
}
</code></pre>

### Operations and Negative Numbers
Less.js adds four arithmetic operations into CSS: addition (+), subtaction (-),  multiplication (*) and division (/). You can use spaces inside those expressions e.g., following two expressions are equivalent: 
* `2 + 3 * 4`
* `2+3*4`. 

This feature interacts with standard CSS in an unfortunate way. CSS declarations use spaces as a separator and they allow also negative values. Correct CSS:
<pre><code>something {
  margin: -1 -2 -3 -4;
}</code></pre>

Combination of spaces as separators, negative numbers and expressions causes spaces to be significant. Two expressions with the same numbers and operators may mean two different things. Declarations in following example differ only in spaces, but their meaning is different:
<pre><code>one {
  margin: 1 -2; //compiles into "margin: 1 -2;"
}
two {
  margin: 1 - 2; //compiles into "margin: -3;"
}
</code></pre>

### Space After Function
Space is not allowed between function name and parenthesis. This is NOT considered a function: `width: increment (15);` and is compiled into `width: increment (15);`. The space must be removed e.g., `width: increment(15);` compiles to `width: 16;`

Note: if they less.js would allow a space after the function name, the grammar would become ambiguous. The only way to differentiate between an identifier followed by expression and an function would be to keep a list of allowed functions and restrict those identifiers on anything except them.

TODO: maybe the last note does not belong to this page

## Variables
### Variables Redefinition
There are some discussions about how variables should behave when being redefined. See https://github.com/cloudhead/less.js/issues/297 and https://github.com/cloudhead/less.js/issues/905 issues in less.js project. Less.js currently behave differently than other less language compiler implementations - in less.js the last variable declaration within the same scope wins.

Sample input:
<pre><code>@var: @a;
@a: 100%;

.lazy-eval {
  width: @var;
}

@a: 50%;
.lazy-eval two {
  width: @var;
}
</code></pre>

Compiles into: 
<pre><code>.lazy-eval {
  width: 50%;
}
.lazy-eval two {
  width: 50%;
}
</code></pre>

Note: variables are officially constants and their value should be defined only once. Technically, this should not matter, because the above style sheet is incorrect less. However, judging from the related discussions, it does matter.

### Nth
Nth expression is not allowed as a variable value. E.g. this is NOT syntactically correct:
<pre><code>@nth:3n+2;
.values:nth-child(@nth) {
  declaration:value;
}</code></pre>

### Triple Variables Indirection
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

