# Deprecated - Unknown Future

## Operations are interpreted only if enclosed in brackets
https://github.com/cloudhead/less.js/pull/1151

Some of related issues:
* https://github.com/cloudhead/less.js/issues/654
* https://github.com/cloudhead/less.js/issues/600
* https://github.com/cloudhead/less.js/issues/974
* https://github.com/cloudhead/less.js/issues/1116#issuecomment-12338538

## Import Statement
The import statement will be modified to act as @import-once https://github.com/cloudhead/less.js/pull/1010

## Selector Escaping Deprecated 
Selector escaping `(~"h1 @{escapedVariable}")` syntax is deprecated in less.js. They will use `@{escapedVariable}` placed directly in the selector.

Less.js references:
* https://github.com/cloudhead/less.js/issues/36
* https://github.com/cloudhead/less.js/pull/698

## Variable as Pseudo class Parameter
Variable as pseudo class parameter is deprecated. Do not use `:nth-child(@number)`, use selector interpolation `:nth-child(@{number})` instead.

Less.js references:
* found it in selectors.less test case https://github.com/cloudhead/less.js/blob/master/test/less/selectors.less#L129

# Mixins Parameters
semicolon vs comma