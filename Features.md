# Overview of EGradle features
> Some of the features described here, can be in current development. If you want to have
> an exact state of your features, please refer integrated EGradle eclipse help of your installation!
> See [YouTube video](https://www.youtube.com/watch?v=m0Lt328q2SE).
## New project wizard 
The wizard enables you to create multi or single gradle projects suitable for eclipse out of the box in a few seconds. Because the wizard uses a simple template approach it's very easy to create own templates.
_(see [New project wizard help page](https://rawgit.com/de-jcup/egradle/master/egradle-plugin-main/html/user_guide/new_project_wizard.html))_
## Gradle editor 
EGradle contains an Editor with 
- Syntax highlighting (customizable)
- Outline view and Quick outline -
  [see YouTube video 1](https://www.youtube.com/watch?v=mVWPi5S4J3I) and [video 2](https://www.youtube.com/watch?v=ywMiPeFKBRQ)
- Code completion and tooltips - [see YouTube video](https://www.youtube.com/watch?v=Aq1YvbGFeG0)
- Bracket switching, bracket auto closing
- Hyperlinking to other gradle files, URLs and also Java and Groovy types
- Parse error handling
- Basic support to edit `.groovy` files as well 
- ...

_(see [Editor help page](https://rawgit.com/de-jcup/egradle/master/egradle-plugin-main/html/user_guide/editor.html))_

## Execute Gradle tasks
### Quick launch dialog
When pressing `CTRL+ALT+SHIFT+END` a quick launch dialog appears, where you can execute simple tasks directly.
_(see [Quick launch help page](https://rawgit.com/de-jcup/egradle/master/egradle-plugin-main/html/user_guide/launch_gradle.html#quick_launch))_
### Launch configurations
For more specialized or recurring task executions, EGradle supports own launch configurations where you can 
- Define wanted subproject (optional)
- Define tasks to execute
- Setup system properties, gradle parameters and special environment settings if necessary

It's the same setup as normal java launch configurations etc. At execution time the output is shown in console

_(see [Launch gradle help page](https://rawgit.com/de-jcup/egradle/master/egradle-plugin-main/html/user_guide/launch_gradle.html))_
## Execute JUnit tests
- JUnit tests can be directly executed by gradle inside IDE with automatic import into JUnit View. Also all current existing JUnit-Report results can be imported by one single click _(see [JUnit-Integration help page)](https://rawgit.com/de-jcup/egradle/master/egradle-plugin-main/html/user_guide/junit-integration.html))_
 
  You can also look at the [YouTube video](https://www.youtube.com/watch?v=_NMBl7dD_Xs).
- Existing Junit tests results from a build (even while build is running) can be quick imported to eclipse by one click - see [YouTube video](https://www.youtube.com/watch?v=2qMDwd-SSh8).

## Gradle multi project integration
- Via "Virtual root project" the gap to root project parts is closed _(see [Virtual root project help page](https://rawgit.com/de-jcup/egradle/master/egradle-plugin-main/html/user_guide/virtual_root_project.html))_. There is also a [YouTube video](https://www.youtube.com/watch?v=NM_8cePJGiI) available describing the feature.


- You can work on single gradle projects too, but the main focus of EGradle is to work on multi projects

## Validation
### Console output validation
Compile and evaluation errors shown in gradle console output are marked as problems with description
_(see [Output validation help page](https://rawgit.com/de-jcup/egradle/master/egradle-plugin-main/html/user_guide/validation.html#output_validation))_. There is also a [YouTube video](https://www.youtube.com/watch?v=J1_HEmAWOe0) available.

### Syntax validation
Groovy syntax errors (means parse errors) are automatically handled by EGradle editor _(see [Editor help page](https://rawgit.com/de-jcup/egradle/master/egradle-plugin-main/html/user_guide/editor.html))_

## Multiple import ways
Of course you can setup EGradle, use "import existing projects", create the virtual root project, close orphaned project,s open new subprojects etc. But EGradle has also an own importer which does these parts automatically - it's your choice how to import.
_(see [Import projects help page](https://rawgit.com/de-jcup/egradle/master/egradle-plugin-main/html/user_guide/import.html))_

## File handling
- Auto derived build folders feature _(see [File handling help page](https://rawgit.com/de-jcup/egradle/master/egradle-plugin-main/html/user_guide/filehandling.html))_

## Other functions
- One click updates all eclipse dependencies + refreshes workspace _(see [Eclipse refresh help page](https://rawgit.com/de-jcup/egradle/master/egradle-plugin-main/html/user_guide/refresh_complete_workspace.html))_
- Keywords like 'BUILD SUCCESSFUL' or 'BUILD FAILED' etc. are color highlighted in console
- Eclipse project decoration: All projects which are contained in current selected gradle root project will be decorated with gradle icons

More details and information can be found at [Wiki Help page](https://github.com/de-jcup/egradle/wiki/Help)