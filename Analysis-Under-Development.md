## @Import

Bug: https://github.com/SomMeri/less4j/issues/19

Less.js supports three import at-rules: `@import`, `@import-once` and `@import-multiple`. The last one is not available yet, but will be in less.js-1.4.0. All three can be used either on style sheet top level, inside ruleset or anything else that is enclosed in `{` curly braces `}`. 

Less.js import statement looks exactly the same as standard CSS one. Its first parameter is either string or `url(...)` and is followed by an optional list of media queries: `@import url(file.css) screen, handheld`. 

Attempts to import css and less files are treated differently and so it is important to understand what is considered CSS file and what is considered less file. If the file name ends with suffix ".css", then the file is considered to be CSS file. Otherwise it is considered to be less file. Less.js supports also url parameters at the end of the name e.g., `file.css?id=123` is considered CSS file.

### CSS File Import
CSS file import statements remain unchanged during the compilation. However, they may change the location during the compilation. All top-level CSS file import statements are printed at the beginning of the style sheet right after the `charset` declarations.



TODO variables and escaped values
TODO less4j supports only top-level imports for now.