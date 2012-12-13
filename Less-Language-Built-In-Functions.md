Less contains four built-in math functions:

* percentage,
* round,
* ceil,
* floor.

Functions names are case sensitive. TODO if the function with some name does not exists ...

## Percentage
Percentage converts numbers into their corresponding percentage values. The number is multiplied by 100 and its units are changed into %. If the parameter is a string, the function attempts to convert it into a number first. If it does not succeed or a parameter is neither a number nor a string, a value `NaN%` is returned.

If the value `NaN%` is about to be returned, less4j produces a warning.

