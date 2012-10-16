Less is an extension of css and any valid css file is also valid less file. This page describes only less language additions into css. The original style sheet language is out of this page scope.

## Variables
[Variables](https://github.com/SomMeri/less4j/wiki/Supported-Less-Language:-Variables) are named values. Each number, color, string or any value can be assigned to a variable and the rest of the sheet then references variable instead of the original value. This makes style sheet maintenance much easier - use them right and each color or margin change will done on one place only. Searching through all style sheet to find all 'blue' just to have them all changed into 'light blue' is no longer needed.

## Operations
Less language supports four arithmetical operations plus '+', minus '-', multiplication '*', division '/' and parentheses '(' ')'. The evaluation of arithmetical expression and their interactions with standard css grammar are explained in [Operations](https://github.com/SomMeri/less4j/wiki/Supported-Less-Language:-Operations) page.

## Nesting
[TODO](https://github.com/SomMeri/less4j/issues/15)

## Mixins
Standard css does not have an easy way to say: I want this ruleset to be just like that one, with this simple modification. If you need multiple rulesets with the same margin and padding, then you have to copy both margin and padding into all of them. When you decide to change their values, then you have to change them on all those copied places.

Mixins are a solution to all these "code repetition" problems. Mixin is a named group of css properties (declarations). You can include a mixin into a ruleset or another structure and all its properties are going to be copied there. All ported mixins features are described in [Mixins](https://github.com/SomMeri/less4j/wiki/Supported-Less-Language:-Mixins) page.

