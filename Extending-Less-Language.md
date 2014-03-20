**Warning:** this feature is still in experimental mode.

If less4j does not contain all functions you need, extend it with custom functions. Custom function must implement `LessFunction` interface. It has two methods:
````java
public interface LessFunction {
  public boolean canEvaluate(FunctionExpression input, List<Expression> parameters);
  public Expression evaluate(FunctionExpression input, List<Expression> parameters, Expression evaluatedParameter, LessProblems problems);
}
````

The `canEvaluate` method analysis input function and returns `true` only if the custom function can evaluate the input. Second `evaluate` method is called only if the `canEvaluate` returned `true`. For example, following custom function evaluates only `constant()` function calls and always returns the same result:
````java
class ConstantFunction implements LessFunction {

  @Override
  public boolean canEvaluate(FunctionExpression input, List<Expression> parameters) {
    return input.getName().equals("constant");
  }

  @Override
  public Expression evaluate(FunctionExpression input, List<Expression> parameters, Expression evaluatedParameter, LessProblems problems) {
    return new IdentifierExpression(input.getUnderlyingStructure(), "fixed");
  }
  
}
````

Use it on following less:
````
div {
  property: fixed;
}
````

to obtain:
````
div {
  property: constant();
}
````

* custom functions are called before build-in functions,
* use clone,