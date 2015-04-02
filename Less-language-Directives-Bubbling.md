Css stylesheet directives like @font-face, @media or @supports must normally be placed on style sheet top level or inside other directives. Less allows them also to be nested into rulesets, mixins or any other less structure.

Css contains two kinds of directives:
* conditional directives e.g., [@media](https://developer.mozilla.org/en-US/docs/Web/CSS/@media), [@supports](https://developer.mozilla.org/en-US/docs/Web/CSS/@supports) and [@document](https://developer.mozilla.org/en-US/docs/Web/CSS/@document),
* non-conditional directives e.g., anything else.

Both conditional and non-conditional directives "bubble up" on top of stylesheet during compilation, however they do it in two different ways.

## Non-Conditional Directives
Non-conditional directives such as `font-face` or `keyframes` are removed from rulesets they are in and 

Example input:
````less
#a {
  color: blue;
  // printed document should be rendered differently - it should not be colored
  @font-face {
    src: made-up-url;
  }
  padding: 2 2 2 2;
}
````

compiles into:
````less
#a {
  color: blue;
}
@font-face {
  src: made-up-url;
}
#a {
  padding: 2 2 2 2;
}
````

## Conditional Directives


Nested directives are "bubbled up" on top of stylesheet during compilation. The bubbling is different 

Css conditional directives [@media](https://developer.mozilla.org/en-US/docs/Web/CSS/@media), [@supports](https://developer.mozilla.org/en-US/docs/Web/CSS/@supports) and [@document](https://developer.mozilla.org/en-US/docs/Web/CSS/@document) define a condition under which css rules inside them apply. They are useful when you need changes in layout or colors for printing, small screen or device type. 

Css specification states that conditional directives @media, @supports and @document must be placed on style sheet top level or inside other directives. Therefore, if the stylesheet contains complicated selectors structures, they have to be maintained on multiple places: outside of directives and inside each one.

Example of selector that must be maintained on two places:
````less
.complicated .selector { //place 1
  margin: 4 4 4 4;
}
@media print {
  .complicated .selector {//place 2
    margin: 0 0 0 0;
  }
}
````

Conditional directives in Less rule can be nested into rulesets, mixins or any other less structures. Compiler interprets nested media as nested exceptions and converts them into equivalent css. Therefore you do not have to maintain the same rulesets and selectors structures inside multiple directives.

With nested directives - compiles into the above css:
````less
.complicated .selector {
  margin: 4 4 4 4;
  @media print {
    margin: 0 0 0 0;
  }
}
````

### Basic Bubbling
As directive "bubble" on top of style sheet, it collects all encountered selectors and copies them into its own body. As a result, all declarations written inside it are going to be applied to the same html elements as normally, but only if the conditions specified by directives are satisfied.

Example input:
````less
#a {
  color: blue;
  padding: 2 2 2 2;
  // printed document should be rendered differently - it should not be colored
  @media print { 
    color: black;
  }
}
````

compiles into:
````less
#a {
  color: blue;
  padding: 2 2 2 2;
}
@media print { // all is good except the color
  #a {
    color: black;
  }
}
````

### Ruleset Nested in Directive
Nested directive can contain rulesets. The directive will bubble on top and selectors will be joined as usually. Following less:
````less
#a {
  @media screen { 
    nested {
      color: green;
    }
  }
  color: blue;
}
````

compiles into: 
````less
#a {
  color: blue;
}
@media screen {
  #a nested {
    color: green;
  }
}
````

### Directive Inside Directive
Directives bubbling keeps their relative order. Following less: 
````less
#a {
  @media screen { 
    nested {
      @supports (transform-origin: 5% 5%) {
        color: green;
        transform-origin: 5% 5%;
      }
    }
  }
  color: blue;
}
````

compiles into:
````less
#a {
  color: blue;
}
@media screen {
  @supports (transform-origin: 5% 5%) {
    #a nested {
      color: green;
      transform-origin: 5% 5%;
    }
  }
}
````