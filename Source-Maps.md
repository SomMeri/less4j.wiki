*Source Maps are currently in development, feature is not available yet and API is not stable yet.*

Source map contains links between compiled css file and its source less files. It is useful whenever you need to know where rulesets in compiled css came from, so you can fix the original less easier. If the browser supports source maps, its debug tools works with original less files instead of compiled css version. More about source maps can be read on on [html5 rocks](http://www.html5rocks.com/en/tutorials/developertools/sourcemaps/) or [tutplus](http://net.tutsplus.com/tutorials/tools-and-tips/source-maps-101/) sites. 

Source maps are currently supported only by Chrome and nightly builds of Firefox. 

Compiled css links its source map via special comment on its last line. In addition, source map contains relative paths to all original less files and to compiled css file. Therefore, renaming/moving source map or generated css involves more then just copying files around. If you rename or move any of these files without updating their relative references, source map stops to work.

Unless told otherwise, less4j assumes that original less, compiled css and generated source map are all stored in the same directory and their names differ only by suffix. It is possible to supply custom name and location for compiled css file, however source map name can not be customized.

### Generating Source Maps - API
`DefaultLessCompiler` always creates source map. However, if the compiler does not know .less and .css files locations, generated source map is not valid. If it knows only .less file location, then it assumes that generated .css file will be stored at the same location and will have the same name.

Compiled css file name is supplied through `cssResultLocation` property of `Configuration` object. 

#### Example - Guessed CSS Location 1
Following code compiles the content of src/sampleInput.less` file without specifying css file location:
````java
File lessFile = new File("src/sampleInput.less").getAbsoluteFile();

LessCompiler compiler = new DefaultLessCompiler();
CompilationResult compilationResult = compiler.compile(lessFile);

System.out.println(compilationResult.getCss());
System.out.println(compilationResult.getSourceMap());
````

The compiler expects the map to be stored in `src/sampleInput.css.map` file and generated .css to be stored in `src/sampleInput.css`. Css looks like this:
````css
.class {
  margin: 1 1 1 1;
}
/*# sourceMappingURL=sampleInput.css.map */
````

source map contains links to both compiled .css and original less files:
````json
{
"version":3,
"file":"sampleInput.css",
"lineCount":1,
"mappings":"AAAAA;",
"sources":["sampleInput.less"],
"names":[".class"]
}
````

#### Example - Guessed CSS Location 2
Using `StringSource` to supply uri of less file location without having to create the file:
````java
URI uri = (new File("src/sampleInput.less")).toURI();
StringSource lessSource = new StringSource(".class { margin: 1 1 1 1; }", "sampleInput.less", uri);
    
LessCompiler compiler = new DefaultLessCompiler();
CompilationResult compilationResult = compiler.compile(lessSource);
````

It creates exactly the same .css and .css.map files as previous example.

#### Example - Custom CSS Location 1
If you want to compile `src/sampleInput.less` into `dist/sampleInput.css`, then you can use following code:
````java
File lessFile = new File("src/sampleInput.less").getAbsoluteFile();
File cssFile = new File("dist/sampleInput.css").getAbsoluteFile();
    
Configuration configuration = new Configuration();
configuration.setCssResultLocation(cssFile);
    
LessCompiler compiler = new DefaultLessCompiler();
CompilationResult compilationResult = compiler.compile(lessFile, configuration);

System.out.println(compilationResult.getCss());
System.out.println(compilationResult.getSourceMap());
````

The compiler expects the map to be stored in `dist/sampleInput.css.map` file, so the generated css looks like this:
````css
.class {
  margin: 1 1 1 1;
}
/*# sourceMappingURL=sampleInput.css.map */
````

generated source map contains links to both compiled .css and original less files:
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

#### Example - Custom CSS Location 2
Using `StringSource` to supply uri of less file location without having to create the file:
````java
File cssFile = new File("dist/sampleInput.css").getAbsoluteFile();
Configuration configuration = new Configuration();
configuration.setCssResultLocation(cssFile);

URI uri = (new File("src/sampleInput.less")).toURI();
StringSource lessSource = new StringSource(".class { margin: 1 1 1 1; }", "sampleInput.less", uri);
    
LessCompiler compiler = new DefaultLessCompiler();
CompilationResult compilationResult = compiler.compile(lessSource, configuration);
````

It creates exactly the same .css and .css.map files as previous example.



Less4j always creates source map, however the map is not fully correct if the name and location of css file are unknown.

 needs to know name and location of css file to be created.





Example:
````java
````



### Using Source Maps

### Moving Source Map 
TODO: what to do in order to move the source map around.
If it is not the case do the following.