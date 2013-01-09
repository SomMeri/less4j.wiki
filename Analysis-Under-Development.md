## @Import

Bug: https://github.com/SomMeri/less4j/issues/19

Less.js supports three import at-rules: `@import`, `@import-once` and `@import-multiple`. The last one is not available yet, but will be in less.js-1.4.0. All three can be used either on style sheet top level, inside ruleset or anything else that is enclosed in `{` curly braces `}`. 

Import at-rules takes either a string or url as parameters.