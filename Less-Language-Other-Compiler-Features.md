## Duplicate Declarations Detection

## Cycle Detection For Variables
As variable can reference any variable accessible in its scope, it is possible to create variable cycles:

    // variables cycle
    @first: @second;
    @second: @first + 1;
    .ruleset {
      padding: @second;
    }

Variables `@first` and `@second` references each other and it is impossible to evaluate their value. Less4j detects such cycles and reports them as errors:

    ERROR 5:16 Cyclic references among variables: @second (5:16) -> @first (3:14) -> @second (2:13) 
