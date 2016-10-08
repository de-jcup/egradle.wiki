# Overview of EGradle features
## Execute Gradle tasks
### Quick launch dialog
When pressing `CTRL+SHIFT+#` a quick launch dialog appears, where you can execute simple tasks directly. 
### Launch configurations
For more specialized or recurring task executions, EGradle supports own launch configurations where you can 
- Define wanted subproject (optional)
- Define tasks to execute
- Setup system properties, gradle parameters and special environment settings if necessary

It's the same setup as normal java launch configurations etc. At execution time the output is shown in console
_(see also [Launching help](https://htmlpreview.github.io/?https://github.com/de-jcup/egradle/blob/master/egradle-plugin-main/html/user_guide/launch_gradle.html))_

## Extra functions
- Virtual root project support _(see [Virtual root project help)](https://htmlpreview.github.io/?https://raw.githubusercontent.com/de-jcup/egradle/master/egradle-plugin-main/html/user_guide/virtual_root_project.html)_
- One click updates all eclipse dependencies + refreshes workspace _(see [Eclipse refresh help](https://htmlpreview.github.io/?https://github.com/de-jcup/egradle/blob/master/egradle-plugin-main/html/user_guide/refresh_complete_workspace.html))_
- JUnit tests can be directly executed by gradle inside IDE with automatic import into JUnit View. Also all current existing JUnit-Report results can be imported by one single click _(see [JUnit-Integration help)](https://htmlpreview.github.io/?https://raw.githubusercontent.com/de-jcup/egradle/master/egradle-plugin-main/html/user_guide/junit-integration.html)_
- Keywords like 'BUILD SUCCESSFUL' or 'BUILD FAILED' etc. are color highlighted in console
- Eclipse project decoration: All projects which are contained in current selected gradle root project will be decorated with gradle icons _(see [Project-Decoration help)](https://htmlpreview.github.io/?https://raw.githubusercontent.com/de-jcup/egradle/master/egradle-plugin-main/html/user_guide/project-decoration.html)_