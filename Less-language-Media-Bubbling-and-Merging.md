Media type can be nested into rulesets, mixins or any other less structures. Compiler interprets nested media as "make exception for this kind of media". The advantage is simple: you do not have to maintain the same rulesets and selectors inside multiple media types. 

## Bubbling
Media types nested into rulesets "bubble" on top of style sheet, collect all selectors encountered on the way up and copy them inside itself. All declarations written inside nested media are going to be applied to the same html elements as normally, but only if their media queries are satisfied.

Example input:

    #a {
      @media screen { 
        color: green;
      }
      color: blue;
    }

compiles into:

    #a {
      color: blue;
    }
    @media screen {
      #a {
        color: green;
      }
    }

It is also possible to nest rulesets inside nested media:

    #a {
      @media screen { 
        nested {
          color: green;
        }
      }
      color: blue;
    }

compiles into:

    #a {
      color: blue;
    }
    @media screen {
      #a nested {
        color: green;
      }
    }

TODO nested ruleset example

TODO example with mixin

## Merging
Media merging happens when the compiler encounters media nested into another media. Whatever is written inside nested media is applied only if both inner and outer media queries are satisfied. It is very similar to rulesets nesting: outer media is compiled as usually, nested media make no difference to it. Inner media queries are combined with outer media queries. 