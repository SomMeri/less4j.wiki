## Less Source
Less4j uses `LessSource` interface to fetch imported files. Less4j does not care what is behind the `LessSource` interface as long as its implementation returns data or throws appropriate exceptions. 

Three important methods:
* `relativeSource(relativePath)` - get less source referenced by `relativePath` parameter,
* `String getContent()` - importing of css and less,
* `byte[] getBytes()` - returns file content in binary form.

The implementation of `equals` and `hashCode` matters. Import uses them to check for multiple imports of the same file and to compile libraries imported as reference. The `equals` should return `true` if and only if two less source objects point to the same underlying less resource.

### Usage
Custom less source is used via `LessCompiler.compile(LessSource inputFile)` method:
````java
//create demo less file and compiler
File inputLessFile = createFile("sampleInput.less", "* { margin: 1 1 1 1; }");
LessCompiler compiler = new ThreadUnsafeLessCompiler();

//use custom less source
CompilationResult compilationResult = compiler.compile(new CustomFileSource(inputLessFile));

//print compiled css
System.out.println(compilationResult.getCss());
````

### Example - Customize Import Directory
A common need is to add non-relative search paths for import statements. Search path is a directory with less files we would like to import e.g., functionality similar to less.js --include-path option.

#### Implementation
Create new LessSource type which would search for files in both current directory and in custom non-relative paths. The easiest way to do it is to override build-in [FileSource](https://github.com/SomMeri/less4j/blob/ba582b29fccaaac780b8b6f4175367ff7ff0e999/src/main/java/com/github/sommeri/less4j/LessSource.java#L225).

Either constructor or `relativeSource` method of the custom less source will contain something like this:
````
this.inputFile = new File(parent.inputFile.getParentFile(), filename);
if (!inputFile.exists()) {
  this.inputFile = new File(CUSTOM_PATH, filename);
}
````