## Operations
Less language supports four arithmetical operations plus '+', minus '-', multiplication '*', division '/' and parentheses '(' ')'. Operations are evaluated in usual order:
* parentheses are evaluated first, 
* multiplication/division takes precedence over addition and subtraction,
* non commutative operations are evaluated from left to right.

Only operations on numbers are supported. Operations on strings, identifiers or anything else are not.

### Final Dimension
Numbers in CSS 

### Empty Separator and Whitespaces

### Ignored In

## Variables
Variables are allowed as either pseudo-classes parameters, function parameters, declarations and media expressions.

They can be defined as a top-level style sheet elements or inside rulesets.

They support also:
* indirection - @@variable,
* list of values -`@variable: 12 23 44;` is a valid declaration,
* scoping - variable defined in ruleset is valid only there and hides top-level variable of the same name,
* redefinition - same variable can defined twice, effectively changing its meaning,
* redefinition vs scope - redefinition of the same variable in a smaller scope will never override the meaning of the outer-scope variable of the same name.

What is not supported:
* triple indirection (@@@variable) - neither less.js supports it.
