## Project requirements

The current plugin supports ant-based and Maven-based Java Standard Edition projects. If you need to use an ANTLR-based parser / lexer in a Java Enterprise Edition project or in a NetBeans module project, create a Java Standard Edition library project (based on ant or Maven) where you will add support for ANTLR, and add a dependence to that new project in your primary project.

## Resource deployment

For enabling your NetBeans project to become an ANTLR-aware project, you need to deploy some resources in its repository. That work is simply done with next steps :

* Launch NetBeans,
* Open the project you want to become ANTLR-aware,
* Select the root node of your project (in tab "_Projects_") or your project root directory (in tab "_Files_")
* Click on menu "File/Add ANTLR support to project"

An output window dedicated for ANTLR plugin should open showing different tasks done with success (or not if your project does not fulfill project requirements).

You should see a new node called "_Source ANTLR grammars_" in tab "_Projects_" of NetBeans explorer. As soon as you build your project another one called "_Generated Sources (antlr4)_" (on ant-based project with plugin release 1.0, it is called "_Generated Sources (antlr)_" for project deployed with plugin 1.1 it is systematically called "_Generated Sources (antlr4)_" whatever build tool you have chosen).

## Creating an ANTLR 4 grammar source

* Select the directory in "_Source ANTLR grammars_" where you want to create an ANTLR 4 grammar source. You can create subdirectories (it is highly recommended) in that directory by creating packages,
* Click on menu "_File/New File..._" and select "_Other_" in "_Categories_" and _G4Template.g4_ in "_File Types_",
* Or by using a contextual menu, right click on "_New_" then _G4Template.g4_

Then modify the template for adapting it to your needs.