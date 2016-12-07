## Project requirements

The current plugin supports ant-based and Maven-based _Java Standard Edition_ projects. If you need to use an ANTLR-based parser / lexer in a _Java Enterprise Edition_ project or in a _NetBeans_ module project, create a _Java Standard Edition_ library project (based on ant or Maven) where you will add support for ANTLR, and add a dependence to that new project in your primary project.

## Resource deployment

For enabling your NetBeans project to become an ANTLR-aware project, you need to deploy some resources in its repository. That work is simply done with next steps :

* Launch NetBeans,
* Open the project you want to become ANTLR-aware,
* Select the root node of your project (in tab "_Projects_") or your project root directory (in tab "_Files_")
* Click on menu "File/Add ANTLR support to project".

An output window dedicated for ANTLR plugin should open showing different tasks done with success (or not if your project does not fulfill project requirements):

* [ANTLR Support Deployment Report for plugins v1.0 and ant-based project](../blob/master/images/1.0/ant/ANTLRSupportDeploymentReport.png)

* [ANTLR Support Deployment Report for plugin v1.1 and ant-based project](../blob/master/images/1.1/ant/ANTLRSupportDeploymentReport.png)

* [ANTLR Support Deployment Report for plugin v1.0 or 1.1 and Maven-based project](../blob/master/images/1.1/maven/ANTLRSupportDeploymentReport.png)

You should see a new node called "_Source ANTLR grammars_" in tab "_Projects_" of NetBeans explorer. As soon as you build your project another one called "_Generated Sources (antlr4)_" (on ant-based project with plugin release 1.0, it is called "_Generated Sources (antlr)_" for project deployed with plugin 1.1 it is systematically called "_Generated Sources (antlr4)_" whatever build tool you have chosen).

* [Project structure for an ant-based project](../blob/master/images/1.1/ant/ProjectStructure.png)

* [Project structure for an Maven-based project](../blob/master/images/1.1/maven/ProjectStructure.png)

The node "_Source ANTLR grammars_" in tab "_Projects_" is associated to a new source directory that you can see in tab "_Files_" of NetBeans explorer. This directory is not the same for ant-based and Maven-based projects:
* For ant-based projects, it is _**grammar**_,
* For Maven-based projects it is _**src/main/antlr4**_

As you have probably noticed, that directory has a sub-directory called _**imports**_ that has two characteristics:
* grammar files deployed in that directory are automatically excluded from code generation,
* grammars deployed in root grammar directory or its sub-directories (imports directory included) may import grammar or token files located in that directory.

Now, you can add your ANTLR 4 grammar sources.

## Creating an ANTLR 4 grammar source

* Select the directory in "_Source ANTLR grammars_" where you want to create an ANTLR 4 grammar source. You can create sub-directories (it is highly recommended) in that directory by creating packages,
* Click on menu "_File/New File..._" and select "_Other_" in "_Categories_" and _G4Template.g4_ in "_File Types_",
* Or by using a contextual menu, right click on "_New_" then select "_Other_" in "_Categories_" and _G4Template.g4_ in "_File Types_". On next use of the contextual menu, _G4Template.g4_ will appear directly at root options,
* Enter the name of your grammar,
* Click on _Finish_ Button.

Then modify the template for adapting it to your needs. You should an error badge in your editor telling your grammar name must be equal to its file name. Correct the grammar statement and the error badge should disappear.

### ant-based project

If you located your grammar file in a sub-directory, then add to your grammar an _@header_ action block for declaring the Java package of your generated parser / lexer:

```
grammar MyGrammar;
@header {
package org.myorganization.mypackage;
}
```

It is important for enabling Java compiler to manage properly its work.

Each time you want to define a package for your generated code, place the corresponding grammar in a sub directory structure following the Java package structure (in NetBeans the simplest way to do it is to create a package on "_Source ANTLR grammars_" in "_Projects_" tab). Otherwise, NetBeans will not able to find generated token files in each grammar file that uses them (leading to an error badge on _tokenVocab_ statement and an error badge for each token reference referencing a token defined in your imported token file).

### Maven-based project

When your grammar is located in a sub-directory, ANTLR plugin for Maven automatically adds a -package option when it calls ANTLR Tool code generator. So you just have to place your grammar in a sub-directory. You do not need to add a Java package statement in your grammar. In fact, if you do it, you wil have two Java package statements in your generated Java code.

## Importing a grammar file and navigation

An imported grammar file must be located in the same directory as the grammar importing it or in ANTLR _imports_ directory.

If the imported grammar cannot be found, an error badge is raised. Otherwise, you should be able to navigate from your grammar to the imported grammar by pressing _Ctrl_ and clicking on the imported grammar name. In the same way, you can navigate from a token reference, fragment reference or a parser rule reference to its definition even if this one is located in another file.

## Importing a token file and navigation

An imported token file must be located in the same directory as the grammar importing it or in destination directory or in ANTLR _imports_ directory.

If your token file is hand written, place it in the same directory as grammars that import it or in _ANTLR imports_ directory.

If your token file is generated by ANTLR code generator, you will have an error badge on _tokenVocab_ statement till you generate code by building your project. Once your code has been generated, the error badge should disappear.

[Error badges generated by an nonexistent imported token file](../blob/master/images/1.1/tokenVocabWithNonExistentTokenFile.png)

[No error badge generated by an existent imported token file](../blob/master/images/1.1/tokenVocabWithExistentTokenFile.png)

If NetBeans is able to find your token file, you can navigate to it by pressing Ctrl and clicking on token file name. In the same way, you can navigate from a token reference in you grammar to its token file definition by pressing Ctrl and clicking on the token reference.

## Referencing Java class

In an ANTLR grammar, you can reference a Java class by defining :

* a _superClass_ statement in an _options_ block,
* a _tokenLabelType_ statement in an _options_ block.

You can define the package of these class by defining it in the class name or by adding a Java import statement in an _@header_ action block :

```
grammar MyGrammar;

@header {
package org.myorganization.mypackage;
import org.myorganization.myotherpackage.MyTokenClass;
import org.myorganization.myotherpackage.MyParserClass;
}

options {
    superClass=MyParserClass; // other possibility : superClass=org.myorganization.myotherpackage.MyParserClass;
    TokenLabelType=MyTokenClass; // other possibility : TokenLabelType=org.myorganization.myotherpackage.MyTokenClass;
}
```

You can easily navigate to that class by pressing _Ctrl_ and clicking on its name.

## Building project

ANTLR code generation is completely integrated into standard NetBeans build process whether ant-based or Maven-based. So you just have to select your project and click on _Build_ button.