# Overview of EGradle features
## Launch mechanism
EGradle supports own launch configurations where you can 
- Define wanted subproject (optional)
- Define tasks to execute
- Setup system properties, gradle parameters and special environment settings if necessary
It's the same setup as normal java launch configurations etc. At execution time the output is shown in console
_(see also [Launching](https://htmlpreview.github.io/?https://github.com/de-jcup/egradle/blob/master/egradle-plugin-main/html/user_guide/launch_gradle.html))_

## Extra functions
- Root project support _(see [Virtual root project)](https://htmlpreview.github.io/?https://raw.githubusercontent.com/de-jcup/egradle/master/egradle-plugin-main/html/user_guide/virtual_root_project.html)_
- Syntax highlighting in Console: Keywords like 'BUILD SUCCESSFUL' or 'BUILD FAILED' etc. are syntax highlighted in console 
- One click updates all eclipse dependencies + refreshes workspace _(see [Eclipse refresh](https://htmlpreview.github.io/?https://github.com/de-jcup/egradle/blob/master/egradle-plugin-main/html/user_guide/refresh_complete_workspace.html))_
- One click imports all existing gradle test results (junit) to junit view. _(see [JUnit-Integration)](https://htmlpreview.github.io/?https://raw.githubusercontent.com/de-jcup/egradle/master/egradle-plugin-main/html/user_guide/junit-integration.html)_
