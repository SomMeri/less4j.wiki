*Source Maps are currently in development, feature is not available yet and API is not stable yet.*

Source map contains links between compiled css file and its source less files. If it is present, browser debug tools work with original less files instead of compiled css version. They make less debugging much easier. More about source maps can be read on on [html5 rocks](http://www.html5rocks.com/en/tutorials/developertools/sourcemaps/) or [tutplus](http://net.tutsplus.com/tutorials/tools-and-tips/source-maps-101/) sites. 

Source maps are currently supported only by Chrome and nightly builds of Firefox. 

Compiled css links its source map via special comment on its last line. In addition, source map links all original less files and compiled css file. Therefore, renaming/moving source map or generated css involves more then just copying files around. If you rename or move any of these files without updating their relative references, 


* correct source map can be generated only if less4j knows the name and location of css file to be created,

Unless told otherwise, less4j assumes that original less, compiled css and generated source map are all stored in the same directory and their names differ only by suffix. It is possible to supply custom name and location for compiled css file.

### Source Map References
Source map contains relative path to generated css file and relative paths to all source files. In addition, generated css file must contain relative path to source map. For example, we compiled less file located at `src/sampleInput.less` into `dist/sampleInput.css` and stored map in `dist/sampleInput.css.map` file. 

Generated css file contains relative link to the map:
````css
.class {
  margin: 1 1 1 1;
}
/*# sourceMappingURL=sampleInput.css.map */
````

Source map contains relative link to both original less file and generated css file:
````json
{
"version":3,
"file":"sampleInput.css",
"lineCount":1,
"mappings":"AAAAA;",
"sources":["../src/sampleInput.less"],
"names":[".class"]
}
````
### Generating Source Maps - API
Programmatically invoked less4j always creates source map. If the name and location of css file are unknown, less4j guesses them from the location of original less file. If the less file location is unknown too, then links between source map and css file are not created. Such maps are incorrect and browsers do not accept them.

Compiled css file name is supplied through `cssResultLocation` property of `Configuration` object. If it is not available, then we assume that css will be stored together with original less file and will have the same name.

Less4j always creates source map, however the map is not fully correct if the name and location of css file are unknown.

Less4j always creates source map, however the map is not fully correct if the name and location of css file are unknown.

 needs to know name and location of css file to be created.





Example:
````java
````



### Using Source Maps

### Moving Source Map 
TODO: what to do in order to move the source map around.
If it is not the case do the following.