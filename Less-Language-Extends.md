If you have two selectors and want them to have exactly the same declarations in exactly the same order on exactly the same css locations, then you have to makes sure that every ruleset that has one of them contains also another one. Less extend keyword allows you to achieve this without having to manually copy any of these two selectors.

Extend allows you to copy selector into every ruleset that contains some other selector. For example, next less sample copies `pre:hover` selector into every ruleset containing `div pre` selector: 
````
pre:hover:extend(div pre) {
  // ... body as usually ...
}
````

Every page element that matches the `pre:hover` selector gains all declarations assigned to `div pre` selector. In that sense, extend brings inheritance into css.

## Syntax Overview
The extend is either attached to a selector or placed into a ruleset. It looks like a pseudoclass with selector parameter optionally followed by the keyword `all`: 
* `:extend(selector)` 
* `:extend(selector all)`


### Attached to Selector
Extend attached to a selector looks like an ordinary pseudoclass with selector as a parameter:
````
pre:hover:extend(div pre)
````

### Inside Ruleset
Extend can be placed into rulesets body using `&:extend(selector)` syntax. Placing extend into a body is a shortcut for placing it into every single selector of that ruleset. 


Extend inside a body:
````
pre:hover, .some-class {
  &:extend(div pre);
}
````

is exactly the same as adding an extend after each selector:
````
pre:hover:extend(div pre), .some-class:extend(div pre) {
}
````

## Extend Basics
Assuming that style sheet contains no media declarations, extend copies selector it is attached to into every ruleset containing selector from the argument. 

Extend keyworkd
TODO

## Extend All
TODO

## Extend Inside Media
TODO
