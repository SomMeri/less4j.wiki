Variables are named values. Each number, color, string or any value can be assigned to a variable and the rest of the sheet then references variable instead of the original value. This makes style sheet maintenance much easier - use them right and each color or margin change will done on one place only. Searching through all style sheet to change all 'blue' into new main theme color is not needed anymore.

Variables can be used:

* [as property values](https://github.com/SomMeri/less4j/wiki/Less-Language-Variables),
* [inside strings](https://github.com/SomMeri/less4j/wiki/Less-Language-Variables#wiki-interpolation>) - the feature is called string interpolation,
* [as part of selectors](https://github.com/SomMeri/less4j/wiki/Less-Language-Selector-Interpolation>) - the feature is called selector interpolation,
* [as part of media queries](https://github.com/SomMeri/less4j/wiki/Less-Language-Variable-as-Media-Query) - the feature is called media query interpolation.

## Defining a Variable
Use `@<variable name>: <variable value>` syntax to define a variable. Variable names are case sensitive and their values can contain any valid css or less value: a number, a string, a list or an [escaped value](https://github.com/SomMeri/less4j/wiki/Less-Language-Escaping).

Examples:

* `@number: 10;`
* `@string: "double quote";`
* `@differentString: "single quote";`

## Using a Variable
Variables can be used either directly, as a reference, inside a string or to generate parts of style sheet structure.

### Directly
Use `@<variable name>` syntax to use variable value directly:

    @number: 10;
    h1 {
      size: @number;
    } 

compiles into

    h1 {
      size: 10;
    } 

### As Reference
If the variable contains a string, then it can act as a reference to another variable. Use `@<variable name>` syntax to use variable value indirectly:

    @number: 10;
    @@reference: "number";
    h1 {
      size: @@reference;
    } 

### Inside a String


### style sheet structure


They support also:
* indirection - @@variable,
* list of values -`@variable: 12 23 44;` is a valid declaration,
* scoping - variable defined in ruleset is valid only there and hides top-level variable of the same name,
* redefinition - same variable can defined twice, effectively changing its meaning,
* redefinition vs scope - redefinition of the same variable in a smaller scope will never override the meaning of the outer-scope variable of the same name.

What is not supported:
* Triple indirection (`@@@variable`) - neither less.js supports it.
* Nth as a variable value (`@variable:3n+2`) - neither less.js supports it.

## Last Declaration Win - Even After Use
Less.js uses last declaration wins strategy. Variable value is replaced by the last declared value withing the same scope - even if the declaration was written after variable usage. Otherwise said, variables are officially constants and their value should be defined only once. 

Example Input:
<pre><code>
@a: 100%;
@var: @a;

.lazy-eval {
  width: @var;
}

@a: 50%;
.lazy-eval two {
  width: @var;
}
</code></pre>

Less.js output:
<pre><code>.lazy-eval {
  width: 50%;
}
.lazy-eval two {
  width: 50%;
}
</code></pre>

Note: Behavior of Less.js variables was under discussion in less.js issue list, see https://github.com/cloudhead/less.js/issues/297 and https://github.com/cloudhead/less.js/issues/905 . The community concluded that variables should be constants and this behavior will not change in the future. 

## Lazy Loading
Less language requires variables to be declared, but it does not require them to  be declared before being used. The variable has to be declared in the current scope. Since this behavior is probably related to the previous point, we will adjust our implementation once two issues mentioned in the above sections close.

This is OK:
<pre><code>@var: @a;
@a: 100%;

.lazy-eval {
  width: @var;
}
</code></pre>

Lazy loading applies also across scopes:
<pre><code>@var: @a;
@a: 100%;

.lazy-eval-scope {
  @a: 9%;
  width: @var;
}
</code></pre>

compiles into:
<pre><code>.lazy-eval-scope {
  width: 9%;
}
</code></pre>

## Variables Value in String - Interpolation<a name="interpolation"></a>
Use `@{variable}` syntax inside string to use variable value. If variable `variable` exists, the expression is replaced by variable value. If parentheses does not contain valid variable name, the expression is left as it is. 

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

### Nested Interpolation
If referenced variable contains another string, that string is interpolated just before being used:
<pre><code>@chained: "outer";
@different: "@{chained}";
@variable: "@{different}";
#workingChain {
  @chained: "inner";
  text: "@{variable}";
}
</code></pre>

Compiled css:
<pre><code>#workingChain {
  text: "inner";
}
</code></pre>

Only referenced variable value is interpolated, not the whole string:
Sample input:
<pre><code>#faultyChain {
  @bbb: "ccc";
  @aaa: "bbb";
  text: "@{@{aaa}}";
}

#anotherTrick {
  @bbb: "ccc";
  @aaa: "@{";
  text: "@{aaa}bbb}";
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

### Named and Shorthand Colors
Both named and shorthand colors are converted into their hex codes before being printed:
Sample input:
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
