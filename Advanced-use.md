## Changing grammar directory

### For ant-based projects

The default grammar directories are (relatively to your project directory):

<ul>
<li>"grammar" for grammars leading to code generation</li>
<li>and "grammar/imports" for imported grammars excluded from code generation</li>
</ul>

### For ant-based projects

The default grammar directories are (relatively to your project directory):

<ul>
<li>"_src/main/antlr4_" for grammars leading to code generation</li>
<li>and "_src/main/antlr4/imports_" for imported grammars excluded from code generation</li>
</ul>

## Disabling semantic checking
Semantic checking may contain some bugs that lead to invalid error messages and file error badging.

In that case, you can disable semantic error checking by folowing next steps (functionnality only available in release 1.1 and later):

* create on your project root a Java property (UTF-8 encoded text file) called _disable_semantic_errors.properties_
* add in that file a Java property called _antlr.semantic.errors.files.excluded_
* Define in that property the list (comma-separated list) of file paths (relative to your grammar directory defined by project property _antlr.generator.src.dir_) you want to exclude from semantic checking

If you want to enable semantic checking for some files again, you can delete these files from the list or delete _disable_semantic_errors.properties_ file. This file or the property may be empty (it is not recommended to delete the property because you will have to come back to current documentation for recovering the property name if you need to disable semantic checking again).