Less is an extension of css and any valid css file is also valid less file. This page describes only less language additions into css. The original style sheet language is out of this page scope.

## Variables
[Variables](https://github.com/SomMeri/less4j/wiki/Less-Language-Variables) are named values. Each number, color, string or any value can be assigned to a variable and the rest of the sheet then references variable instead of the original value. This makes style sheet maintenance much easier - use them right and each color or margin change will done on one place only. Searching through all style sheet to change all 'blue' into new main theme color is not needed anymore.

Variables can be used:

* [as property values](https://github.com/SomMeri/less4j/wiki/Less-Language-Variables),
* [inside strings](https://github.com/SomMeri/less4j/wiki/Less-Language-String-Interpolation) - the feature is called string interpolation,
* [as part of selectors](https://github.com/SomMeri/less4j/wiki/Less-Language-Selector-Interpolation>) - the feature is called selector interpolation,
* [as part of media queries](https://github.com/SomMeri/less4j/wiki/Less-Language-Variable-as-Media-Query) - the feature is called media query interpolation.

## Operations & Functions
Less language supports four [arithmetical operations](https://github.com/SomMeri/less4j/wiki/Less-Language-Operations) plus '+', minus '-', multiplication '*', division '/' and parentheses '(' ')'. Use them to specify sizes and colors as relative to other sizes and colors. The evaluation of arithmetical expression is very intuitive, but their interaction with standard css can occasionally lead to subtle gotchas. If you run into one of them or just want to be warned in advance, read [operations](https://github.com/SomMeri/less4j/wiki/Less-Language-Operations) and [quirks](https://github.com/SomMeri/less4j/wiki/Quirks) pages.

Less supports also several [build-in functions](https://github.com/SomMeri/less4j/wiki/Less-Language-Built-In-Functions). 

## Escaping
Some browsers accept additional proprietary non-standard non-css syntax on top of the usual css. Less is build on top of standard css and therefore may not recognize it. You may also need to put an otherwise non-parseable value inside a variable and use it to dynamically build selector or other css part during compilation time (see selectors and media queries interpolation).

[Escaping](https://github.com/SomMeri/less4j/wiki/Less-Language-Escaping) allows you to use any arbitrary string as property value, variable value or as a selector.

## Nesting
A ruleset can be written inside another ruleset. The compiler then removes inner ruleset, places it right after the outer ruleset and combines their selectors together. This helps to avoid repetition whenever style sheet contains multiple rulesets with similar selectors. Common part is placed into the outer ruleset while each nested ruleset can add its own parts.

[Nested](https://github.com/SomMeri/less4j/wiki/Less-language-Nesting) ruleset can use all variables and mixins defined in the outer one, but it will not contain outer selector css properties.

## Mixins
Standard css does not have an easy way to say: I want this ruleset to be just like that one, with this simple modification. If you need multiple rulesets with the same margin and padding, then you have to copy both margin and padding into all of them. When you decide to change the shared part, then you have to change it on all those copied places.

Mixins are a solution to all these "code repetition" problems. Mixin is a named group of css properties (declarations). You can include a mixin into a ruleset or another structure and all its properties are going to be copied there. All ported mixins features are described in [Mixins](https://github.com/SomMeri/less4j/wiki/Less-Language-Mixins) page.

## Namespaces
[Namespace](https://github.com/SomMeri/less4j/wiki/Less-Language-Namespaces) encapsulate a group of mixins under common name. They have two purposes:
* avoid naming conflicts in bigger projects,
* encapsulate/isolate a group of mixins from outside world. 

## Selectors Interpolation
It is also possible to [interpolate variables in selectors](https://github.com/SomMeri/less4j/wiki/Less-Language-Selector-Interpolation). The selector can reference any variable available in its scope and is build during the compile time. This feature cuts down on repetition a bit and is especially useful in combination with mixins. As mixins parameter can be placed into its nested ruleset selector, mixin can be used to add almost any kind of dynamically built selectors into their callers.

Note: interpolated selectors can not be used as mixins.

## Media Bubbling, Merging and Variables
Media type can be [nested into rulesets, mixins or any other less structures](https://github.com/SomMeri/less4j/wiki/Less-language-Media-Bubbling-and-Merging). Compiler interprets nested media as "make exception for this kind of media". The advantage is simple: you do not have to maintain the same rulesets and selectors inside multiple media types. In practice, Media types nested into rulesets "bubble" on top of style sheet, collect all selectors encountered on the way up and copy them inside itself. All declarations written inside nested media are going to be applied to the same html elements as normally, but only if their media queries are satisfied.

Media merging happens when the compiler encounters media nested into another media. Whatever is written inside nested media is applied only if both inner and outer media queries are satisfied. It is very similar to rulesets nesting: outer media is compiled as usually, nested media make no difference to it. Inner media queries are combined with outer media queries. 

Finally, media query can be [placed into a variable](https://github.com/SomMeri/less4j/wiki/Less-Language-Variable-as-Media-Query) and reused on multiple places. It is very similar to selectors escaping.

## Import
Less [import statements](https://github.com/SomMeri/less4j/wiki/Less-Language-Import) allow style sheets to import other style sheets. Less supports both CSS and less files import. Imported CSS and less files are treated differently. While the compiler does not modify CSS import statements and outputs them as they were written, less import statements are processed. All mixins, namespaces, variables and anything else defined in imported less files are available to be used in importing sheet.

## Other Compiler Features
Less compilers performs few additional output optimizations. Those are described in [Other Compiler Features](https://github.com/SomMeri/less4j/wiki/Less-Language-Other-Compiler-Features) wiki page.

