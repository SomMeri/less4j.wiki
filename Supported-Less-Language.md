Less is an extension of css and any valid css file is also valid less file. This page describes only less language additions into css. The original style sheet language is out of this page scope.

Each chapter on this page explains one ported less features:
 - mixins,
 - operations,
 - rules nesting (not written yet),
 - variables.

## Mixins
Standard css does not have an easy way to say: I want this ruleset to be just like that one, with this simple modification. If you need multiple rulesets with the same margin and padding, then you have to copy both margin and padding into all of them. When you decide to change their values, then you have to change them on all those copied places.

Mixins are a solution to all these "code repetition" problems. Mixin is a named group of css properties (declarations). You can include a mixin into a ruleset or another structure and all its properties are going to be copied there. 

Less mixins are quite powerful:
 - They can be parametrized and parameters syntax is surprisingly flexible.
 - Each mixin can have a guard - an entry. If the condition is not satisfied, mixin can not be used. 
 - Each mixin can be marked as !important.
 - Each mixin can have an entry pattern - an old version of guards which may be deprecated in the future.

Each of these features is described in a separate section. In addition, last two sections of the mixins chapter deal with scoping and rulesets nesting inside mixins. If you are new to less, make sure to read the scoping section. Less treatment of the scope is a bit unusual and you can avoid some surprises this way.

### Syntax Overview
Mixin declaration have four parts: a name, parameters, guard condition and a body. The name must start with a dot '.', but there are no other rules about it. If it is a valid css class name, then it is also a valid mixins name. Both parameters and a guard condition are optional and explained in their own sections. The body is enclosed in curly braces '{}' and contains a list of declarations.
 - `.mixinsName(parameters) when (guard condition) { declaration: value; }`

Place a dot '.' and mixins name wherever you want to include its properties. The name can be followed by a parentheses with a list of parameters and by the !important keyword. It must end with semicolon ';'.
 - `.mixinsName(parameters) !important;`

### Parameters
This section describes how to deal with mixins parameters. It is split into multiple sub-sections:
 - mixin with no parameters,
 - mixins with parameters,
 - special collector parameter,
 - default all arguments variable.

#### Mixin Without Parameters
Simplest possible mixin has no parameters and no guard condition. Since there are no parameters, the parentheses after its name is optional. Both forms are correct:
 - `.mixin() {...}`,
 - `.mixin {...}`.

Mixin declaration without it is considered to be both a ruleset and a mixin. It can be included into other structures and its properties are going to be copied there, exactly the same way as a regular mixin. The only two differences between them. First, the original declaration is treated differently:
 - with parentheses: declaration is removed and does not appear in the result css,
 - without parentheses: declaration is also a ruleset and is copied into the output.

Second, pure mixins do not allow nested rulesets:
 - with parentheses: nested rulesets are not allowed,
 - without parentheses: nested rulesets are allowed.

The parentheses can be omitted also when including mixin into other places. Both `.mixin();` and `.mixin;` placements are equivalent and there is no difference between them.

Create and use two mixins without parameters:
<pre><code>.mixin() {
&nbsp;&nbsp;color: #33acfe;
}
.mixinNoParentheses {
&nbsp;&nbsp;margin: 2 2 2 2;
}
.some .selector div {
&nbsp;&nbsp;.mixin;
&nbsp;&nbsp;.mixinNoParentheses ();
}
</code></pre>

compiles into:
<pre><code>.mixinNoParentheses {
&nbsp;&nbsp;margin: 2 2 2 2;
}
.some .selector div {
&nbsp;&nbsp;color: #33acfe;
&nbsp;&nbsp;margin: 2 2 2 2;
}
</code></pre>

It is legal to declare multiple mixins with the same name. Later definition does not redefine previous one, all of them are valid. Less will join all their properties into one big group:
<pre><code>.mixin() {
&nbsp;&nbsp;color: #33acfe;
}
.mixin() {
&nbsp;&nbsp;margin: 2 2 2 2;
}
.some .selector div {
&nbsp;&nbsp;.mixin;
}
</code></pre>

compiles into:
<pre><code>.some .selector div {
&nbsp;&nbsp;color: #33acfe;
&nbsp;&nbsp;margin: 2 2 2 2;
}
</code></pre>

#### Explicit Parameters
Parameters do not have types and act as local variables inside the mixin. It is possible to give them default value and thus declare them as optional. Of course, if some parameter has a default value, then all following parameters must have one too. Mixins with parameters have one limitation: they do not allow nested rulesets inside their bodies.

Parameters are comma separated and look like ordinary variables:
 - without default values: `.name(@param1, @param2, ..., param)`,
 - with default value: `.name(@param1: red, @param2: 4, ..., param: "http://www.google.com")`.

Declare and use mixin with three parameters. Last parameter is optional:
<pre><code>.mixin(@color, @padding, @margin: 2) {
&nbsp;&nbsp;color: @color;
&nbsp;&nbsp;padding: @padding;
&nbsp;&nbsp;margin: @margin @margin @margin @margin;
}
.some .selector div {
&nbsp;&nbsp;.mixin(#33acfe, 4);
}
</code></pre>

compiles into:
<pre><code>.some .selector div {
&nbsp;&nbsp;color: #33acfe;
&nbsp;&nbsp;padding: 4;
&nbsp;&nbsp;margin: 2 2 2 2;
}
</code></pre>

As before, it is legal to define multiple mixins with the same. Less will join properties of all that can apply. If you used the mixin with one parameter e.g. `.mixin(green);`, then properties of all mixins with exactly one mandatory parameter will be used:
<pre><code>.mixin(@color) {
&nbsp;&nbsp;color: @color;
}
.mixin(@color, @padding:2) {
&nbsp;&nbsp;color: @color;
&nbsp;&nbsp;padding: @padding;
}
.mixin(@color, @padding, @margin: 2) {
&nbsp;&nbsp;color: @color;
&nbsp;&nbsp;padding: @padding;
&nbsp;&nbsp;margin: @margin @margin @margin @margin;
}
.some .selector div {
&nbsp;&nbsp;.mixin(#008000);
}
</code></pre>

compiles into:
<pre><code>.some .selector div {
  color: #008000;
  color: #008000;
  padding: 2;
}
</code></pre>

#### Collector Parameter
Collector parameter collects all unmatched parameters and must be used as a last mixin parameter. It allow mixin to accept arbitrary big number of parameters. Collector parameter is denoted using three dots `...` and can be either named or unnamed:

Named collector parameter:
<pre><code>.mixin(@collected...) {
&nbsp;&nbsp;declaration: @collected;
}
.mixin(@a, @collected...) {
&nbsp;&nbsp;declaration: @collected;
}
#collector {
&nbsp;&nbsp;.mixin(0, 1, 2, 3, 'end');
}
</code></pre>

result:
<pre><code>#collector {
&nbsp;&nbsp;declaration: 0 1 2 3 'end';
&nbsp;&nbsp;declaration: 1 2 3 'end';
}
</code></pre>

Unnamed collector parameter:
<pre><code>.mixin(...) {
&nbsp;&nbsp;declaration: value;
}
.mixin(@a, ...) {
&nbsp;&nbsp;declaration: @a;
}
#collector {
&nbsp;&nbsp;.mixin(0, 1, 2, 3, 'end');
}
</code></pre>

result:
<pre><code>#collector {
&nbsp;&nbsp;declaration: value;
&nbsp;&nbsp;declaration: 0;
}
</code></pre>

#### Default @arguments Variable
All mixins arguments are collected in a list and stored inside the `@arguments` variable. Every mixin with at least one parameter has the `@arguments` variable available.

@arguments used together with unnamed collector parameter:
<pre><code>.mixin(...) {
&nbsp;&nbsp;declaration: @arguments;
}
.mixin(@a, ...) {
&nbsp;&nbsp;declaration: @a @arguments;
}
#collector {
&nbsp;&nbsp;.mixin(0, 1, 2, 3, 'end');
}
</code></pre>

result:
<pre><code>#collector {
&nbsp;&nbsp;declaration: 0 1 2 3 'end';
&nbsp;&nbsp;declaration: 0 0 1 2 3 'end';
}
</code></pre>

Note: the @arguments variable name is not reserved. You can create custom parameter or variable with the same name. The default @arguments will not be available anymore, custom one takes precedence:
<pre><code>.mixin(...) {
@arguments: 10;
&nbsp;&nbsp;declaration: @arguments;
}
.mixin(@a, @b, @arguments...) {
&nbsp;&nbsp;declaration: @arguments;
}
#collector {
&nbsp;&nbsp;.mixin(0, 1, 2, 3, 'end');
}
</code></pre>

result:
<pre><code>#collector {
&nbsp;&nbsp;declaration: 10;
&nbsp;&nbsp;declaration: 2 3 'end';
}
</code></pre>

### !important
Mixin can be used together with the `!important` keyword. If you place `!important` after the mixin call, all properties included by it will be marked as important.

Sample input:
<pre><code>.mixin (@a: 0) {
  border: @a;
  boxer: @a;
}
.unimportant {
  .mixin(1); 
}
.important {
  .mixin(2) !important; 
}
</code></pre>

compiled into:
<pre><code>.unimportant {
  border: 1;
  boxer: 1;
}
.important {
  border: 2 !important;
  boxer: 2 !important;
}
</code></pre>

Note: less.js implementation of this feature has a bug does not work with nested mixins (https://github.com/cloudhead/less.js/issues/740)

### Guards
A guard contains condition attached to a mixin. Each mixin can have multiple guards separated by comma ',' and condition inside the guard must be enclosed in parentheses `.mixin(...) when guard1, guard2, ..., guardn`. A mixin with multiple guards is used only if at least one guard is satisfied. Otherwise said, the comma does 'or'.

Mixin with two guards, each guard have one condition:
<pre><code>.mixin(@a, @b) when (@a&lt;10),(@b&lt;10) {
&nbsp;&nbsp;declaration: @a @b;
}
#guarded {
&nbsp;&nbsp;.mixin(100, 1);
}
</code></pre>

result:
<pre><code>#guarded {
&nbsp;&nbsp;declaration: 100 1;
}
</code></pre>

#### Comparison Operators
Less language contains five comparison operators: '&gt;', '&gt;=', '=', '=&lt;' and  '&lt;'. The equality comparator can compare either numbers or identifiers. It is unable to compare string and colors. Remaining four operators work only with numbers.

In addition, numbers comparison ignores suffixes and types. Only the number part is important:
<pre><code>.mixin(@var) when (@var&lt;10%) {
&nbsp;&nbsp;declare: percents;
}
.mixin(@var) when (@var=4px) {
&nbsp;&nbsp;declare: pixels;
}
#tryNumber {
&nbsp;&nbsp;.mixin(4);
}
</code></pre>

result:
<pre><code>#tryNumber {
&nbsp;&nbsp;declare: percents;
&nbsp;&nbsp;declare: pixels;
}
</code></pre>

Note (todo): we are not sure whether this behavior is intentional. The next less.js release is a bugfix one, so we will retest guards after once it is out.

#### The 'true' Keyword
Less contains the keyword 'true'. True is case sensitive and is the only non-boolean value that evaluates as true:
<pre><code>.mixin(@var) when (true) {
&nbsp;&nbsp;declare: @var;
}
.mixin(@var) when (45) {
&nbsp;&nbsp;declare: fail;
}
#tryNumber {
&nbsp;&nbsp;.mixin(value);
}
</code></pre>

result:
<pre><code>#tryNumber {
&nbsp;&nbsp;declare: value;
}
</code></pre>

#### Boolean Expressions
Guards allow limited expression grammar. Guard condition can be negated using the 'not' keyword and guard conditions can be joined by the 'and' keyword.

Less supports two boolean operators 'not' and 'and':
<pre><code>.mixin(@var) when (@var&lt;10%) and (@var&lt;4px) {
&nbsp;&nbsp;declare: passed and;
}
.mixin(@var) when not (@var&gt;10%) and not (@var&gt;4px) {
&nbsp;&nbsp;declare: passed not;
}
#tryNumber {
&nbsp;&nbsp;.mixin(5);
}
</code></pre>

result:
<pre><code>#tryNumber {
&nbsp;&nbsp;declare: passed and;
&nbsp;&nbsp;declare: passed not;
}
</code></pre>

<b>Important:</b> the 'and' inside the guard  takes precedence over the comma ',' between guards:
<pre><code>.orImportance () when (true), (false) and (false) { 
&nbsp;&nbsp;content: guard was evaluated first;
}
#orImportance { .orImportance; }
</code></pre>

result:
<pre><code>#orImportance {
&nbsp;&nbsp;content: guard was evaluated first;
}
</code></pre>

Note on parentheses: additional parentheses are not allowed. Following two mixins are not syntactically correct:
<pre><code>.mixin() when ((false) and (false)) { 
&nbsp;&nbsp;declaration: not supported;
}
.mixin(@var) when ((@var&lt;10)) { 
&nbsp;&nbsp;declaration: not supported;
}
</code></pre>

#### Boolean Functions
This feature was not implemented yet.

### Pattern Matching
Pattern matching is guards predecessor. Its purpose is similar: turn on and off mixins depending on some condition. Any parameter in mixin declaration can be replaced by a pattern. A pattern must be a simple expression: an identifier, a string, a color or a number. Pattern empowered mixin is used the same way as regular mixin. Less then compares supplied values against declared patterns and use it only if they match.

Mixin declaration, first and third parameters have been replaced by patterns:
<pre><code>.mixin(pattern, @a, 4px) { 
&nbsp;&nbsp;declaration: @a;
}
</code></pre>

With the exception of colors, a required and supplied patterns must match exactly. This is major difference against how guards have been treated. In particular:
 - quote type around the string must match,
 - number suffix and type must match.

Example, quote type:
<pre><code>.mixin(...) { 
&nbsp;&nbsp;//catch all mixin to avoid "No matching definition" compiler complains
}
.mixin(@a, 'value') { 
&nbsp;&nbsp;declaration: single quote;
}
.mixin(@a, "value") { 
&nbsp;&nbsp;declaration: double quote;
}
#singleQuote { 
&nbsp;&nbsp;.mixin(2, 'value'); 
}
#doubleQuote { 
&nbsp;&nbsp;.mixin(2, "value"); 
}
</code></pre>

result:
<pre><code>#singleQuote {
&nbsp;&nbsp;declaration: single quote;
}
#doubleQuote {
&nbsp;&nbsp;declaration: double quote;
}
</code></pre>

Example, number suffix:
<pre><code>.mixin(...) { 
&nbsp;&nbsp;//catch all mixin to avoid "No matching definition" compiler complains
}
.mixin(@a, 4px) { 
&nbsp;&nbsp;declaration: @a;
}
#rightPattern { 
&nbsp;&nbsp;.mixin(2, 4px); 
}
#wrongPattern { 
&nbsp;&nbsp;.mixin(2, 4%); 
}
</code></pre>

result:
<pre><code>#rightPattern {
&nbsp;&nbsp;declaration: 2;
}
</code></pre>

Colors are a bit different, pattern match colors by value and ignores the way it was supplied:
<pre><code>.mixin(red) {
&nbsp;&nbsp;declare: red;
}
.mixin(#ff0000) {
&nbsp;&nbsp;declare: #ff0000;
}
#colorByName {
&nbsp;&nbsp;.mixin(red);
}
#colorByCode {
&nbsp;&nbsp;.mixin(#ff0000);
}
</code></pre>

result:
<pre><code>#colorByName {
&nbsp;&nbsp;declare: red;
&nbsp;&nbsp;declare: #ff0000;
}
#colorByCode {
&nbsp;&nbsp;declare: red;
&nbsp;&nbsp;declare: #ff0000;
}
</code></pre>

Note: pattern in mixin declaration must be written exactly. You can not use expressions to calculate patterns. The following mixin definition is incorrect:
<pre><code>.mixin(1+2){
&nbsp;&nbsp;//not a valid mixin
}
</code></pre>

### Scoping and Validity
Less is a declarative language and that has important consequences on where and how are mixins valid. Mixins are valid within the *whole* scope where they have been defined. *Whole* means anywhere - even before they have been being declared. 

Mixin can be used before being declared:
<pre><code>.some .selector div {
&nbsp;&nbsp;.mixin;
}
.mixin() {
&nbsp;&nbsp;color: #33acfe;
}
</code></pre>

compiles into:
<pre><code>.some .selector div {
&nbsp;&nbsp;color: #33acfe;
}
</code></pre>

When less looks for a mixin to be used, it looks into the smallest possible scope first. Only names are considered, parameters number and guard conditions are ignored. It looks into higher level scopes only if no mixin with the same name is found. Once less found a scope with at least one same name mixin, it will stop the scope search. The next step is to eliminate all mixins with wrong number of parameters or unsatisfied guard conditions. Only the properties of remaining mixins are joined and replace the mixin call. 

Mixins defined inside smaller scopes overshadows mixins defined in higher scopes:
<pre><code>.mixin() {
&nbsp;&nbsp;color: #33acfe;
}
.some .selector div {
&nbsp;&nbsp;.mixin() {
&nbsp;&nbsp;&nbsp;&nbsp;padding: 2;
&nbsp;&nbsp;}
  .mixin;
}
</code></pre>

compiles into:
<pre><code>.some .selector div {
&nbsp;&nbsp;padding: 2;
}
</code></pre>

Mixins defined inside smaller scopes overshadow mixins defined in higher scopes:
<pre><code>.mixin() {
&nbsp;&nbsp;color: #33acfe;
}
.some .selector div {
&nbsp;&nbsp;.mixin(@size) {
&nbsp;&nbsp;&nbsp;&nbsp;padding: @size;
&nbsp;&nbsp;}
  .mixin;
}
</code></pre>

compiles into:
<pre><code>.some .selector div {
&nbsp;&nbsp;//empty, the only mixin withing the same scope does not match
}
</code></pre>

### Nesting
Generally speaking, it is not allowed to nest ruleset into a mixin. Less does not support it. However, this rule has one notable exception: mixin without parameters defined without empty parentheses. You can nest another rule into such mixin.

Example input:
<pre><code>.mixin {
&nbsp;&nbsp;color: #33acfe;
&nbsp;&nbsp;nested ruleset {
&nbsp;&nbsp;&nbsp;&nbsp;margin: 2 2 2 2;
&nbsp;&nbsp;}
}
.some .selector div {
&nbsp;&nbsp;.mixin;
}
</code></pre>

compiles into:
<pre><code>.mixin {
&nbsp;&nbsp;color: #33acfe;
}
.mixin nested ruleset {
&nbsp;&nbsp;margin: 2 2 2 2;
}
.some .selector div {
&nbsp;&nbsp;color: #33acfe;
}
.some .selector div nested ruleset {
&nbsp;&nbsp;margin: 2 2 2 2;
}
</code></pre>

## Operations
Less language supports four arithmetical operations plus '+', minus '-', multiplication '*', division '/' and parentheses '(' ')'. Operations are evaluated in usual order:
* parentheses are evaluated first, 
* multiplication/division takes precedence over addition and subtraction,
* non commutative operations are evaluated from left to right.

Only operations on numbers are supported. Operations on strings, identifiers or anything else are not. Less.js supports also operations on colors.

### Units
Numbers in CSS can have specified units: `21px 14cm 4.56%`. Less does not convert between different units, it takes numbers as they are. The result of mathematical operation is assigned leftmost explicitly stated unit type.

Example:
* Input: `property: 2 + 5px - 3cm`
* Output: `property: 4px`

Example:
* Input: `property: (2 + 5px) - 3%`
* Output: `property: 4px`

### Empty Separator and Whitespaces
Less language allows spaces inside mathematical expressions and those spaces are considered insignificant: this `10 - 5` is equivalent to `10-5`. 

This is very reasonable feature, but it has an unfortunate conflict with CSS separators. CSS allows spaces as separators - this is called an empty separator. For example, following declaration uses an empty separator: `declaration: 10 23;`. CSS allows also negative numbers as parameters and valid declaration can contain two negative numbers separated by an empty separator `10 -5`.

The result is an ambiguity: a space can either represent a separator or can be just an unimportant part of the expression. Less4j solves this ambiguity in following way: a space before minus '-' represents an empty separator only if:
* does not follow arithmetical operator `10+<not a separtor>-5`,
* is followed by minus '-',
* that minus is not followed by another space.

Note: there is slight subtle difference between less4j and less.js handling of the space around unary minus. This difference will be dealt with in the future, see: TODO link the associated issue

<pre><code>
selector {
&nbsp;&nbsp;declaration: 10 - -5;//not an unary operator - compiles into "declaration: 15"
&nbsp;&nbsp;declaration: 10 - 5;//space after '-' - compiles into "declaration: 5"
&nbsp;&nbsp;declaration: 10- 5;//space after '-' - compiles into "declaration: 5"
&nbsp;&nbsp;declaration: 10-5;//no space anywhere - compiles into "declaration: 5"
&nbsp;&nbsp;declaration: 10 -5;//element space operator element no - it is an empty separator and compiles into "declaration: 10 -5"
}
</code></pre>

<b>Important</b>: the same rules apply for expressions in parentheses. This may lead to unintuitive results and compile errors. The example of unintuitive result is the `something: (12 (13 + 10 -23))` declaration. The space before '-' is interpreted as a separator and the expression compiles into a list of three numbers `something: 12 23 -23`.

Compile errors happen when user tries to perform an operation over a parentheses with a list. For example, `((13 -23) + 12)` is parsed as "the list of two numbers (13 -23) plus 12". This causes compilation errors, because arithmetic operators can act only on numbers.

The above expression can be fixed either by 
* adding a space between '-' and 23 e.g., `((13 - 23) + 12)`,
* removing space before '-' e.g., `((13-23) + 12)`.

It is possible that less.js will change this behavior in the future. Related issue and discussion on the topic: https://github.com/cloudhead/less.js/issues/952 . However, even if it changes, the space as a separator vs meaningless space ambiguity will remain in top-level expressions (those without parentheses).

### Ignored In
As the `font` property can contain a ratio `font: 12pt/14pt sans-serif`, math expressions following the font property are not evaluated. Note: less4j implementation may remove some whitespaces from the font declarations. If it turns out to be a problem, we will fix it. 

The same holds for aspect-ratio and device-aspect-ratio media features. As they can contain ratio, ratio expressions in them are ignored.

List of all properties and media features with ignored expressions:
* font,
* aspect-ratio,
* device-aspect-ratio,
* min-aspect-ratio,
* max-aspect-ratio,
* min-device-aspect-ratio,
* max-device-aspect-ratio.

The following input remains unchanged by the translation:<pre><code>@media (max-aspect-ratio: 58/80) {
&nbsp;&nbsp;property: 3em;
}
selector {
&nbsp;&nbsp;font: 12px/16px Arial;
}
</code></pre>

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
* Triple indirection (`@@@variable`) - neither less.js supports it.
* Nth as a variable value (`@variable:3n+2`) - neither less.js supports it.
* Using variables inside strings - this feature was not implemented yet: https://github.com/SomMeri/less4j/issues/20. 
* Lazy loading strategy - this is rather important. 
* Last-win-even-after-use less.js strategy - theoretically, this should not matter because less variables are officially ‘constants’ in that they can only be defined once. Practically, it probably does matter.

### Last Declaration Win - Even After Use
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

### Lazy Loading
Less language requires variables to be declared, but it does not require them to  be declared before being used. The variable has to be declared in the current scope. Since this behavior is probably related to the previous point, we will adjust our implementation once two issues mentioned in the above sections close.

This is OK:
<pre><code>@var: @a;
@a: 100%;

.lazy-eval {
  width: @var;
}
</code></pre>


