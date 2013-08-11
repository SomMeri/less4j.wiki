*Source Maps are currently in development, feature is not available yet and API is not stable yet.*

Source map contains links between compiled css file and its source less files. It is useful whenever you need to know where rulesets in compiled css came from, so you can fix the original less easier. If the browser supports source maps, its debug tools works with original less files instead of compiled css version. More about source maps can be read on on [html5 rocks](http://www.html5rocks.com/en/tutorials/developertools/sourcemaps/) or [tutplus](http://net.tutsplus.com/tutorials/tools-and-tips/source-maps-101/) sites. 

Source maps are currently supported only by Chrome and nightly builds of Firefox. 

This page starts with an [overview](https://github.com/SomMeri/less4j/wiki/Source-Maps#overview) and then describes how to use `LessCompiler` interface to [generate](https://github.com/SomMeri/less4j/wiki/Source-Maps#generating-source-maps---api) source maps. The last section describes how to [move source maps](https://github.com/SomMeri/less4j/wiki/Source-Maps#moving-source-map) around file system once they are created. Source map generation via command line is explained on [another page](https://github.com/SomMeri/less4j/wiki/Command-Line-Options).

### Overview
Compiled css links its source map via special comment on its last line. In addition, source map contains relative paths to all original less files and to compiled css file. Therefore, renaming/moving source map or generated css involves more then just copying files around. If you rename or move any of these files without updating their relative references, source map stops to work.

Unless told otherwise, less4j assumes that original less, compiled css and generated source map are all stored in the same directory and their names differ only by suffix. It is possible to supply custom name and location for compiled css file, however source map name can not be customized.

### Generating Source Maps - API
`LessCompiler` always creates source map. However, if the compiler does not know .less and .css files locations, generated source map is not valid. If it knows only .less file location, then it assumes that generated .css file will be stored at the same location and will have the same name.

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

### Moving Source Map 
Moving .less, .css and .css.map files is straightforward as long as their relative positions do not change. However, if you move only some of these files or if you change their names, then you have to update their relative paths too:
* change relative path from css to source map inside `/*# sourceMappingURL=<name>.css.map */` comment at the end of css file,
* change relative path from source map to css file inside `file` property of source map json,
* change relative path from source map to less files inside `sources` property of source map json.
