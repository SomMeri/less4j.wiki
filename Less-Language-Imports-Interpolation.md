Use `@{variable}` syntax inside import urls to use variable value. If variable variable exists, the expression is replaced by variable value. If parentheses does not contain valid variable name, the expression is left as it is and results in an invalid file name.

Sample input:
```
@file: "file"; //define variable
@import "@{file}.less"; //interpolate inside mixin
@import url(@{file}.less); //interpolate inside mixin
```

### Limitations
There are two main limitations:
* Imports interpolation sees only variables defined in previous imports. It does not see variables defined in later imports. 
* Imports interpolation never sees variables returned from mixins. It sees only directly defined variables.

Example 1:

Example 2: 

