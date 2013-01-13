Less import statements allow style sheets to import other style sheets. Less supports both CSS and less files import. Imported CSS and less files are treated differently. While the compiler does not modify CSS import statements and outputs them as they were written, less import statements are processed. All mixins, namespaces, variables and anything else defined in imported less files are available to be used in importing sheet.

## Css vs Less
If the file name ends with suffix ".css", then the file is considered to be CSS file. Otherwise it is considered to be less file. Less.js supports also url parameters at the end of the name e.g., `file.css?id=123` is considered CSS file. 

In addition, if the import statement lack any suffix at all, the compiler adds ".less" in the end of the name. Therefore, the attempt to import "my-library" file will include "my-library.less" file.

## Syntax
Less supports three import statements: `@import`, `@import-once` and `@import-multiple` (the last one is available only in 1.4.0). They all share the same syntax.

As in CSS, the import statement must be followed by a string or url and optional media queries. All these are correct import statements:

    @import url("import/blue-theme.css?id=123");
    @import-once url('import/blue-theme.less');
    @import-multiple url(import/blue-theme.css) screen and (max-width: 400px);

    @import "import/blue-theme.css" screen and (max-width: 400px);
    @import 'import/blue-theme.less' handheld;
    @import 'import/blue-theme.less';

Names of files to be imported are always relative to current file. If the file "/data/main.less" contains `@import 'import/lib.less'` statement, less will import for "/data/import/lib.less".

File separator: Less4j supports "/" as file separator on any platform - use it if you want to compile the same way anywhere. In addition, it supports whatever file separator is standard on platform it runs on. E.g., you have to use "/" on linux and either "/" or "\" on windows. 

## Different Import Kinds
There is only one difference between `@import`, `@import-once` and `@import-multiple` statements: how many time can be the same file imported.

The statement `@import-once` will not import file that was already imported. It does not matter which import statement has been used to import previous file copy nor whether previous import used media queries or not. It ignores also previous import statement location does matter. The only thing being compared is file name.

    @import-once 'lib1.less' handheld; // will be imported
    @import-once 'lib1.less'; // will be ignored

    @import-once "lib2.less"; // will be imported
    @import-once url(lib2.less); // will be ignored

The statement `@import-multiple` imports the file whether it was already included or not.

    @import-multiple 'lib1.less' handheld; // will be imported
    @import-multiple 'lib1.less'; // will be imported

    @import-multiple "lib2.less"; // will be imported
    @import-multiple url(lib2.less); // will be imported

The statement `@import` acts differently before and after 1.4.0. It acts as `@import-multiple` in all older versions and as `@import-once` in all less.js versions after 1.4.0. Current version of less4j supports the older pre-1.4.0 behavior, but this WILL change in the future.