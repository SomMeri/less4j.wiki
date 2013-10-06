If you have two selectors and want them to have exactly the same declarations in exactly the same order on exactly the same css locations, then you have to makes sure that every ruleset that has one of them contains also another one. Less extends keyword allows you to achieve this without having to manually copy any of these two selectors.

Extend looks like a pseudoclass with one parameter. The selector with extend as a pseudoclass is copied into every ruleset that contains a selector specified as its parameter.

It is attached to a selector and its parameter is also a selector. The selector it is attached to 

It acts on a selector it is attached to and copies it into every ruleset containing its selector argument.

For example:
````
pre:hover:extend() {
}
````

If a selector extends another one, the selector is copied into every ruleset that 



 end and takes selector as a parameter. The compiler 

The extend is a pseudoclais very powerful concept that brings inheritance into css.