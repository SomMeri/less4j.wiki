Media type can be nested into rulesets, mixins or any other less structures. Compiler interprets nested media as "make exception for this kind of media". The advantage is simple: you do not have to maintain the same rulesets and selectors inside multiple media types. 

## Bubbling
Media types nested into rulesets "bubble" on top of style sheet, collect all selectors encountered on the way up and copy them inside itself. All declarations written inside nested media are going to be applied to the same html elements as normally, but only if their media queries are satisfied.

Example input:

    #a {
      color: blue;
      padding: 2 2 2 2;
      @media print { // all is good except the color
        color: black;
      }
    }

compiles into:

    #a {
      color: blue;
      padding: 2 2 2 2;
    }
    @media print { // all is good except the color
      #a {
        color: black;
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

nested rulesets are combined as usually: 

    #a {
      color: blue;
    }
    @media screen {
      #a nested {
        color: green;
      }
    }

## Merging
Media merging happens when the compiler encounters media nested into another media. Whatever is written inside nested media is applied only if both inner and outer media queries are satisfied. It is very similar to rulesets nesting: outer media is compiled as usually, nested media make no difference to it. Inner media queries are combined with outer media queries. 

Sample input:

    @media print { 
      .class {
        margin: 3 3 3 3;
        color: black;
        @media (max-width: 117px) { // margin should be smaller in small media
          margin: 1 1 1 1;
        }
      }
    }

compiles into:

    @media print {
      .class {
        margin: 3 3 3 3;
        color: black;
      }
    }
    @media print and (max-width: 117px) { // margin should be smaller in small media
      .class {
        margin: 1 1 1 1;
      }
    }

Any media can describe multiple mediums. If this is the case, then each medium query described by inner media type is combined with each medium query described by outer media:

    @media print, screen { 
      .class {
        // ... whatever ...
        @media (max-width: 117px), (max-device-aspect-ratio: 1367/768) {
          margin: 1 1 1 1;
        }
      }
    }

compiles into:

    @media print, handheld {
      .class {
        // ... whatever ...  
      }
    }
    @media print and (max-width: 117px), handheld and (max-width: 117px), 
    print and (max-device-aspect-ratio: 1367/768), handheld and (max-device-aspect-ratio: 1367/768) {
     .class {
        margin: 1 1 1 1;
      }
    }

Note: CSS speci