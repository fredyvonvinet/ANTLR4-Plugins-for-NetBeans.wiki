## Project requirements

The current plugin supports ant-based and Maven-based Java Standard Edition projects. If you need to use an ANTLR-based parser / lexer in a Java Enterprise Edition project or in a NetBeans module project, create a Java Standard Edition library project (based on ant or Maven) where you will add support for ANTLR, and add a dependence to that new project in your primary project.

## Resource deployment

For enabling your NetBeans project to become an ANTLR-aware project, you need to deploy some resources in its repository. That work is simply done with next steps :

* Launch NetBeans,
* Open the project you want to become ANTLR-aware,
* Select the root node of your project (in tab "_Projects_") or your project root directory (in tab "_Files_")
* Click on menu "File/Add ANTLR support to project"

An output window dedicated for ANTLR plugin should open showing different tasks done with success (or not if your project does not fulfill project requirements).

## Creating an ANTLR 4 grammar source

