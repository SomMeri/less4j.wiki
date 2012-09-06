## Variables
Variables are allowed as either pseudo-classes parameters, function parameters, declarations and media expressions.

They can be defined as a top-level style sheet elements or inside rulesets.

They support also:
* indirection - @@variable,
* scoping - variable defined in ruleset is valid only there and hides top-level variable of the same name,
* redefinition - same variable can defined twice, effectively changing its meaning.

What is not supported:
* triple indirection (@@@variable) - neither less.js supports it.
