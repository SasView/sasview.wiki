Code Scene Pull Request Integration
===================================

CodeScene is a code analysis tool that helps to identify technical debt in software projects, gives insights in how to improve the technical debt, and offers planning and integration tools to minimize technical debt in existing and future work.

CodeScene has two primary modes of operation; the first is to run weekly scans on a repository, and the second is to analyze pull requests to analyze new code. Currently, the weekly scans are run for [sasview](https://codescene.io/projects/64300/), [sasdata](https://codescene.io/projects/69169/), and [sasmodels](https://codescene.io/projects/69170/), with pull request integration to come in a phased manner

The weekly scan gives each project file a score out of ten based on the existing technical debt in the file. The summary page shows the average code health score, the average score for files with the highest development activity (Hotspots), and the worst performer. The summary also lists files recently improved and those that declined in health.

Pull request integration is an automated tool that analyzes new code submitted through pull requests. If the analysis finds a critical health issue, all of which are outlined below, the bot will give comments on each failing issue, and submit a review with changes requested.

Scoring System
--------------
> Code Health is an aggregated metric based on 25+ factors scanned from the source code. The code health factors correlate with increased maintenance costs and an increased risk for defects. Code Health is a model that correlates measurable aspects of your code with positive or negative outcomes for your project.

The scoring system is from 0.0 to 10.0, with 10.0 being the highest possible score. The coding rules, listed below, are used as criteria for determining the score, but the algorithm is not published. To achieve a 10.0, all code must meet the default code rules and thresholds, as defined by CodeScene. For pull requests in sasview repositories that use the tool, CodeScene will only accept a pull request if all of the rules and thresholds set in our configuration files are met.

https://codescene.io/docs/guides/technical/code-health.html

Pull Request Integration Scheme
-------------------------------
Pull request integration will be implemented in a staged process. Currently, sasdata is the only repository with any integration, setup using a configuration file in the repo, but every check is turned off to start.

Integration plan:
* Write an ADR on CodeScene usage and code health (In progress - https://github.com/orgs/SasView/discussions/3171#discussioncomment-14214525)
* Write a wiki outlining the errors associated with CodeScene and how to fix them (in progress - this wiki!)
* Add a CodeScene configuration file to every repo, with every check turned off (In progress - done for [sasdata](https://github.com/SasView/sasdata/tree/master/.codescene), todo for sasview and sasmodels)
* Enable the Minimal Safety Net for the sasdata repo
  * Set the weights of `Brain Method`, `Bumpy Road Ahead`, and `Low Cohesion` to 0.5.
* Enable the Minimal Safety Net for all repos, and add the Quality Guardians checks to sasdata
  * Set the weights of `Brain Method`, `Bumpy Road Ahead`, and `Low Cohesion` to 0.5 for sasmodels and sasview
  * Set the weights of `Brain Method`, `Bumpy Road Ahead`, and `Low Cohesion` to 1.0 and the weights for all other elements to 0.5 in sasdata.
* Enable the Quality Guardians checks to all repos and add the Elevate Code Health checks to sasdata
  * Set the weights of `Brain Method`, `Bumpy Road Ahead`, and `Low Cohesion` to 1.0 and the weights for all other elements to 0.5 in sasmodels and sasview.
  * Set the weights for all elements to 1.0 in sasdata
* Enable the Elevate Code Health checks to all repos
  * Set the weights for all elements to 1.0 in all repos.
* Use project planning tools in CodeScene to improve code health in hot spots for all repos

https://codescene.io/docs/guides/pr-integration/integrate-into-ci-cd.html

Pull Request Blockers and How to Fix Them
-----------------------------------------

Definitions:
* Module: Either an importable python module, or a class for the purpose of this wiki section. 
* Function: Either a top-level, stand-alone function, or a class-level method.
* Variable: Any variable within a module or function as defined here.
* Element: A variable or function as defined here.

Coding Rules:
* <u>Minimal Safety Net</u>: Ensures existing hotspots don't get worse, new code is healthy, and certain critical rules are not broken

  * _Brain Class (God Class)_
    * __Indicates:__ A class has a large set of unrelated logic and has grown very large.
    * __Why This Should Be Fixed:__ Large classes can be difficult to modify, extend, and debug. Also, dissimilar logic within a class will result in functions and variables that have no relationship to each other, so finding those elements to modify them will be difficult.
    * __How to Fix:__ Create smaller classes, each with their own unified logic elements, and, if needed, refer to those classes from the original God Class.
    * __Example Fix:__ https://github.com/SasView/sasview/pull/3776 - The [FittingWidget](https://github.com/SasView/sasview/blob/main/src/sas/qtgui/Perspectives/Fitting/FittingWidget.py) class once housed all fitting-related logic, making it difficult to change due to its enormity. The staged refactoring separated the God Class into a series of logical sub-widgets.

  * _Brain Method (God Method)_
    * __Indicates:__ A single, large method or function that does a large number of, often unrelated, tasks.
    * __Why This Should Be Fixed:__ Large modules can be difficult to modify and debug. Also, having a large functions often results in code duplication, that could be rectified using smaller functions for each logical section of the larger function.
    * __How to Fix:__ Separate logical parts of the larger method into many, smaller methods, each for a singular operation. Name the method based on the operation it is performing.

  * _Bumpy Road Ahead_
    * __Indicates:__ A function has deeply nested conditional statements within it.
    * __Why This Should Be Fixed:__ The deeper the nesting, the more difficult for a human to read and follow the logic, and the larger number of operations a module must perform to complete the task. Nested logic can often be simplified, minimizing both the number of operations, but also the number of lines of code.
    * __How to Fix:__ Either move some of the nested elements into their own modules, or rethink how the logic can be written.

  * _Low Cohesion_
    * __Indicates:__ A module has multiple unrelated tasks and/or variables.
    * __Why This Should Be Fixed:__ If elements in a module are unrelated, finding the logical element and debugging them will be more difficult for developers.
    * __How to Fix:__ Move the unrelated element(s) to its/their own module, or to an existing module that makes more sense.
    * __Example Fix:__ https://github.com/SasView/sasview/pull/3535 - Moved many user-specific file handling methods into the user.py module to better enable developers in finding these methods, and helps avoid circular logic when they are imported.

* <u>Quality Guardians</u>: In addition to the Minimal Safety Net, checks for advisory rules, which are often more subjective on why they should be changed. These rules often have objective values defining limits to the rules, but the reason for the rule is not so objective. Examples include maximum lines of code in modules, classes, and functions. If the code is all cohesive and broken into functions per logic element, the rule can be ignored, but that isn't typical with large modules.

  * _Code Duplication_
    * __Indicates:__ Similar logic is duplicated in multiple places, and when one area is modified, the other also requires changes.
    * __Why This Should Be Fixed:__ Duplicated code often requires all places with the duplicated code to change when the logic needs to change.
    * __How to Fix:__ Create a separate module that has the duplicated code and call that module from the original modules.

  * _Complex Conditional_
    * __Indicates:__ An expression has multiple, branched logical operations within it.
    * __Why This Should Be Fixed:__ This is similar to Bumpy Road, but for conditionals with a large number of options. Each conditional adds process time and requires future developers to know why all conditionals exist.
    * __How to Fix:__ Add a match/case for speed, add an Enum to replace the if/elses, and/or subclass the base class for specific cases.

  * _Complex Method_
    * __Indicates:__ 
    * __Why This Should Be Fixed:__ 
    * __How to Fix:__ 
    * __Example Fix:__ 

  * _Constructor Over-Injection_
    * __Indicates:__ The class constructor has a large number of parameters, suggesting the class also has a large number of parameters.
    * __Why This Should Be Fixed:__ Passing a large number of parameters to a class suggests the class might be a God Class. Also, calling and reading the class may be difficult due to the number of arguments.
    * __How to Fix:__ Either break up the class, similarly to a God Class, or use the `**kwargs` argument to allow arbitrary arguments to be passed to the method, and use `setattr(self, key, value)` to set the class variables through iteration.

  * Cyclomatic Complexity
    * __Indicates:__ A high number of conditional statements in a function. 
    * __Why This Should Be Fixed:__
    * __How to Fix:__
    * __Example:__

  * Deep, Global Nested Complexity
    * __Indicates:__ 
    * __Why This Should Be Fixed:__ 
    * __How to Fix:__ 
    * __Example Fix:__ 

  * Deep, Nested Complexity
    * __Indicates:__ Conditional statements within conditional statements, within conditional statements...
    * __Why This Should Be Fixed:__ 
    * __How to Fix:__ 
    * __Example Fix:__ 

  * Duplicated Assertion Blocks
    * __Indicates:__ Multiple functions have the same assert statements.
    * __Why This Should Be Fixed:__ 
    * __How to Fix:__ 
    * __Example Fix:__ 

  * Excess Number of Function Arguments
    * __Indicates:__ 
    * __Why This Should Be Fixed:__ 
    * __How to Fix:__ 
    * __Example Fix:__ 

  * Global Conditionals
    * __Indicates:__ 
    * __Why This Should Be Fixed:__ 
    * __How to Fix:__ 
    * __Example Fix:__ 

  * Large Assertion Blocks
    * __Indicates:__ A function has consecutive assert statements.
    * __Why This Should Be Fixed:__ 
    * __How to Fix:__ 
    * __Example Fix:__ 

  * Large Embedded Code Block
    * __Indicates:__ 
    * __Why This Should Be Fixed:__ 
    * __How to Fix:__ 
    * __Example Fix:__ 

  * Large Method
    * __Indicates:__ Modules with a large number of lines of code.
    * __Why This Should Be Fixed:__ 
    * __How to Fix:__ 
    * __Example Fix:__ 

  * Lines of Code in a Single File
    * __Indicates:__ 
    * __Why This Should Be Fixed:__ 
    * __How to Fix:__ 
    * __Example Fix:__ 

  * Lines of Declarations in a Single File
    * __Indicates:__ 
    * __Why This Should Be Fixed:__ 
    * __How to Fix:__ 
    * __Example Fix:__ 

  * Missing Arguments Abstractions
    * __Indicates:__ 
    * __Why This Should Be Fixed:__ 
    * __How to Fix:__ 
    * __Example Fix:__ 

  * Number of Functions in a Single Module
    * __Indicates:__ A module has a large number of functions in it.
    * __Why This Should Be Fixed:__ The larger logic base a module has, the more likely you will be able to separate the module into smaller, more focused modules. Doing this makes the code more human readable and maintainable.
    * __How to Fix:__ 
    * __Example Fix:__ 

  * Overall Code Complexity
    * __Indicates:__ 
    * __Why This Should Be Fixed:__ 
    * __How to Fix:__ 
    * __Example Fix:__ 

  * Overall Function Size
    * __Indicates:__ A function with more lines of code than is set in the configuration setting `function_lines_of_code_alert`.
    * __Why This Should Be Fixed:__ Large functions can almost always be separated into smaller, logical bits. By separating, the code becomes more human readable, thus, more maintainable.
    * __How to Fix:__ 
    * __Example Fix:__ 

  * Primitive Obsession
    * __Indicates:__ Basic types (e.g. `str`, `float`, `int`, etc.) are used to represent complex concepts (e.g. `EmailAddress`, `Money`, `ZipCode`, etc.)
    * __Why This Should Be Fixed:__ 
    * __How to Fix:__ 
    * __Example Fix:__ 

  * String Heavy Function Arguments
    * __Indicates:__ A function is passed a large number of strings as a part of the function call.
    * __Why This Should Be Fixed:__ Strings are often used in lieu of other objects that should be used instead.
    * __How to Fix:__ 
    * __Example Fix:__ 

Thresholds:

The following thresholds are set in the `.codescene/code-health-rules.json` file.
* constructor_max_arguments - 7
* file_lines_of_code_for_alert - 5000
* file_lines_of_code_for_critical_alert - 2500
* file_lines_of_code_for_warning - 1000
* file_mean_cyclomatic_complexity_warning - 8
* function_bumpy_road_bumps_for_warning - 8
* function_bumpy_road_nesting_level_depth - 25
* function_complex_conditional_branches_alert - 25
* function_complex_conditional_branches_warning - 10
* function_cyclomatic_complexity_alert - 25
* function_cyclomatic_complexity_warning - 5
* function_lines_of_code_alert - 2500
* function_lines_of_code_warning - 100
* function_max_arguments - 7
* function_nesting_depth_warning - 10
