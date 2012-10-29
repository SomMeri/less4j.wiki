Most rulesets can act also as namespaces. Namespace encapsulates a group of mixins under common name. They are used to avoid naming conflicts in bigger projects.

For now, less4j uses much stricter namespace naming rules then less.js. Only class rulesets can be used as a namespace e.g., the selector must have form `#name`. Less.js allows much wider range of namespaces names ([issue 39](https://github.com/SomMeri/less4j/issues/39)).  

* What it is
* Can be used before being declared
* Scoping preference - first mixin, then arguments, then the rest of definition scope, then caller scope
* Link known bug, it is not likely to be fixed soon. 

TODO