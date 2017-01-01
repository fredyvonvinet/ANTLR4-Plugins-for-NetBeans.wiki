## Changing grammar directory

### For ant-based projects

The default grammar directories are (relatively to your project directory):

* "<i>grammar</i>" for grammars leading to code generation
* and "<i>grammar/imports</i>" for imported grammars excluded from code generation

You can change these directories by changing the value of next project properties (Java properties defined in _nbproject/project.properties_ file):
* _antlr.generator.src.dir_
* _antlr.generator.import.dir_

### For Maven-based projects

The default grammar directories are (relatively to your project directory):

* "_src/main/antlr4_" for grammars leading to code generation
* and "_src/main/antlr4/imports_" for imported grammars excluded from code generation

These directories are the default directories for Maven ANTLR 4 plugin. Please see the documentation of that plugin in available in ANTLR project for adapting your POM file to other directories.

But it is highly recommended not to do it or hyperlinks will not be functional (ANTLR grammar location is currently hard-coded for default directory).

## Disabling semantic checking
Semantic checking may contain some bugs that lead to invalid error messages and file error badging.

In that case, you can disable semantic error checking by following next steps (functionality only available in release 1.1 and later):

* create on your project root a Java property file (UTF-8 encoded text file) called _disable_semantic_errors.properties_
* add in that file a Java property called _antlr.semantic.errors.files.excluded_
* Define in that property the list (comma-separated list) of file paths (relative to your grammar directory defined by project property _antlr.generator.src.dir_) you want to exclude from semantic checking

If you want to enable semantic checking for some files again, you can delete these files from the list or delete _disable_semantic_errors.properties_ file. This file or the property may be empty (it is not recommended to delete the property because you will have to come back to current documentation for recovering the property name if you need to disable semantic checking again).