*Source Maps are currently in development, feature is not available yet and API is not stable yet.*

Source map links compiled css file to its source less files. If it is available, browser debug tools show original less files instead of css version. They are currently supported only by Chrome and nightly builds of Firefox. You can read more about them on [html5 rocks](http://www.html5rocks.com/en/tutorials/developertools/sourcemaps/) or [tutplus](http://net.tutsplus.com/tutorials/tools-and-tips/source-maps-101/) sites. 

Source map contains relative path to generated css file and relative paths to all source files. In addition, generated css file must contain relative path to source map. This has two important consequences:
* source map can be generated only if less4j knows the name and location of css file to be created,
* renaming/moving source map or generated css involves more then just copying files around.

### Generating Source Maps - API
Less4j assumes that source map will be stored in the same folder as compiled css file. Its file name is also assumed to be the same as compiled css file name with additional .map suffix.

Compiled css file name is supplied through `cssResultLocation` property of `Configuration` object. If it is not available, source map will not be generated. 

Example:
````java
````



### Using Source Maps

### Moving Source Map 
TODO: what to do in order to move the source map around.
If it is not the case do the following.