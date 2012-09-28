## Grammar Design
Css uses whitespace as a separator in expressions and selectors. It is quite unfortunate, because the rest of the grammar ignores whitespaces. So we have two options:
* leave whitespaces in the token stream and parse them explicitly,
* suppress whitespaces and then create special rules to handle places where they are NOT allowed.

It still seems like the second option is better one, but it results in not-so-nice hacks in some places. See the expression function parsing and ParsersSemanticPredicates.isFunctionStart method for an example of such compromise.
