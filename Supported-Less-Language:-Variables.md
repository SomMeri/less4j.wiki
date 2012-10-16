Variables are named values. Each number, color, string or any value can be assigned to a variable and the rest of the sheet then references variable instead of the original value. Variables are allowed as either pseudo-classes parameters, function parameters, declarations and media expressions.

They can be defined as a top-level style sheet elements or inside rulesets.

They support also:
* indirection - @@variable,
* list of values -`@variable: 12 23 44;` is a valid declaration,
* scoping - variable defined in ruleset is valid only there and hides top-level variable of the same name,
* redefinition - same variable can defined twice, effectively changing its meaning,
* redefinition vs scope - redefinition of the same variable in a smaller scope will never override the meaning of the outer-scope variable of the same name.

What is not supported:
* Triple indirection (`@@@variable`) - neither less.js supports it.
* Nth as a variable value (`@variable:3n+2`) - neither less.js supports it.
* Using variables inside strings - this feature was not implemented yet: https://github.com/SomMeri/less4j/issues/20. 
* Lazy loading strategy - this is rather important. 
* Last-win-even-after-use less.js strategy - theoretically, this should not matter because less variables are officially ‘constants’ in that they can only be defined once. Practically, it probably does matter.

## Last Declaration Win - Even After Use
Less.js uses last declaration wins strategy. Variable value is replaced by the last declared value withing the same scope - even if the declaration was written after variable usage.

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

Behavior of Less.js variables is under discussion in less.js issue list, see https://github.com/cloudhead/less.js/issues/297 and https://github.com/cloudhead/less.js/issues/905 . It is possible that the behavior of less.js will change in the future. Once less.js closes these two issues, less4j will adjust its own implementation to match whatever they decide.

Note: variables are officially constants and their value should be defined only once. 

## Lazy Loading
Less language requires variables to be declared, but it does not require them to  be declared before being used. The variable has to be declared in the current scope. Since this behavior is probably related to the previous point, we will adjust our implementation once two issues mentioned in the above sections close.

This is OK:
<pre><code>@var: @a;
@a: 100%;

.lazy-eval {
  width: @var;
}
</code></pre>


