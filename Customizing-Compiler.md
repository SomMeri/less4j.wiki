## Less Source
Less4j uses `LessSource` interface to fetch imported files. Less4j does not care what is behind the `LessSource` interface as long as its implementation returns data or throws appropriate exceptions. 

Three important methods:
* `relativeSource` - get  referenced source,
* `String getContent` - importing of css and less,
* `byte[] getBytes()` - used from data-uri function - it encodes file content into base64.

The implementation of `equals` and `hashCode` matters. Import uses them to check for multiple imports of the same file and to compile libraries imported as reference. The `equals` should return `true` if and only if two less source objects point to the same underlying less resource.

Then you just have to use `CompilationResult compile(LessSource inputFile)` method of `LessCompiler` interface to compile your sources.

### Example - Customize Import Directory
A common need is to specify a directory where LESS can find the files that we would like to import using. To achieve this, create new LessSource type (maybe from [FileSource](https://github.com/SomMeri/less4j/blob/ba582b29fccaaac780b8b6f4175367ff7ff0e999/src/main/java/com/github/sommeri/less4j/LessSource.java#L225)) which would search for files in both current directory and in custom non-relative paths. 

Using custom less source:
````java
//create demo less file and compiler
File inputLessFile = createFile("sampleInput.less", "* { margin: 1 1 1 1; }");
LessCompiler compiler = new ThreadUnsafeLessCompiler();

//use custom less source
CompilationResult compilationResult = compiler.compile(new CustomFileSource(inputLessFile));

//print compiled css
System.out.println(compilationResult.getCss());
````

Either constructor or `relativeSource` method of the custom less source will contain something like this:
````
this.inputFile = new File(parent.inputFile.getParentFile(), filename);
if (!inputFile.exists()) {
  this.inputFile = new File(CUSTOM_PATH, filename);
}
````