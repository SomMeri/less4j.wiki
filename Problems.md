## Ratio Versus Division
Ratio is a value type defined in http://www.w3.org/TR/css3-mediaqueries/ . Quote: <quote>The \<ratio\> value is a positive (not zero or negative) \<integer\> followed by optional whitespace, followed by a solidus (‘/’), followed by optional whitespace, followed by a positive \<integer\>. </quote>

The division in expressions uses the same symbol (solidus ‘/’), so there is no way to difference them. Ratio can be used only in aspect-ratio and device-aspect-ratio media query properties.

Not sure what Less.js does in this situation. 

## Grammar Design
Css uses whitespace as a separator in expressions and selectors. It is quite unfortunate, because the rest of the grammar ignores whitespaces. So we have two options:
* leave whitespaces in the token stream and parse them explicitly,
* suppress whitespaces and then create special rules to handle places where they are NOT allowed.

It still seems like the second option is better one, but it results in not-so-nice hacks in some places. See the expression function parsing and ParsersSemanticPredicates.isFunctionStart method for an example of such compromise.
