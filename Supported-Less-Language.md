Less is an extension of css and any valid css file is also valid less file. This page describes only less language additions into css. The original style sheet language is out of this page scope.

## Variables
[Variables](https://github.com/SomMeri/less4j/wiki/Supported-Less-Language:-Variables) are named values. Each number, color, string or any value can be assigned to a variable and the rest of the sheet then references variable instead of the original value. This makes style sheet maintenance much easier - use them right and each color or margin change will done on one place only. Searching through all style sheet to change all 'blue' into new main theme color is no longer needed.

## Operations
Less language supports four [arithmetical operations](https://github.com/SomMeri/less4j/wiki/Supported-Less-Language:-Operations) plus '+', minus '-', multiplication '*', division '/' and parentheses '(' ')'. Padding can be defined as twice as big as another one or a box size can be defined to be half another box size.

The evaluation of arithmetical expression is very intuitive, but their interaction with standard css can occasionally lead to subtle gotchas. If run into one of them or just want to be warned in advance, read [operations](https://github.com/SomMeri/less4j/wiki/Supported-Less-Language:-Operations) and [quirks](https://github.com/SomMeri/less4j/wiki/Quirks) pages.

## Nesting
Nesting explanation is still open: 
 - [open issue](https://github.com/SomMeri/less4j/issues/15),
 - [less.js documentation](http://lesscss.org/#-nested-rules).

## Mixins
Standard css does not have an easy way to say: I want this ruleset to be just like that one, with this simple modification. If you need multiple rulesets with the same margin and padding, then you have to copy both margin and padding into all of them. When you decide to change their values, then you have to change them on all those copied places.

Mixins are a solution to all these "code repetition" problems. Mixin is a named group of css properties (declarations). You can include a mixin into a ruleset or another structure and all its properties are going to be copied there. All ported mixins features are described in [Mixins](https://github.com/SomMeri/less4j/wiki/Supported-Less-Language:-Mixins) page.

