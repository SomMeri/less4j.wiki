Most rulesets can act also as namespaces. Namespace encapsulates a group of mixins under common name. They are used to avoid naming conflicts in bigger projects. For now, less4j uses much stricter namespace naming rules then less.js. Only class rulesets can be used as a namespace e.g., the selector must have form `#name`. Less.js allows much wider range of namespaces names ([issue 39](https://github.com/SomMeri/less4j/issues/39)).  

Any mixin nested inside a namespace ruleset belongs to that namespace and can be called using `namespace > mixin(param1, ..., paramn)` syntax. Declare a namespace and use its mixin:

    //declare namespace with one mixin
    #ns {
      .square(@param) {
        width: @param;
        height: @param;
      }
    }

    .box {
      //use the namespace
      #ns > .square(10px);
    }     

Compiles to:

    .box {
      width: 10px;
      height: 10px;
    }

It is legal to nest a namespace inside another one. In addition, mixins inside the namespace are matched as usually, e.g. all matching mixins are going to be used. Following less is equivalent to the previous one:

    //declare namespace with one mixin
    #outer { 
      #ns {
        .square(@param) {
          width: @param;
        }
        .square(@param) {
          height: @param;
        }
      }
    }

    .box {
      //use the namespace
      #outer > #ns > .square(10px);
    }     

Compiles to:

    .box {
      width: 10px;
      height: 10px;
    }



## Matching Namespaces
As usually, a namespace is valid withing the whole scope where it has been defined and can be used before it has been defined. If multiple namespaces match the reference, all of them are going to be used.

Next less snipped it compiled into the same result as all previous:

    .box {
      //use the namespace
      #ns > .square(10px);
    }     

    // namespace is split into two parts - part 1
    #ns {
      .square(@param) {
        width: @param;
      }
    }
    // namespace is split into two parts - part 2
    #ns {
      .square(@param) {
        height: @param;
      }
    }

## Scoping
Namespace scoping chapter address two different issues:
 - Which variables and mixins are available inside the namespace.
 - If multiple scopes contains namespaces with conflicting names, which one is going to be used.

Each issue is addressed in separate section.

### Scope Available Inside the Namespace
TODO

### Namespace References Resolution
TODO

* Scoping preference - first mixin, then arguments, then the rest of definition scope, then caller scope
* Link known bug, it is not likely to be fixed soon. 

