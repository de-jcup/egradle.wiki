![EGradle Banner Image](https://github.com/de-jcup/egradle/blob/master/egradle-plugin-main/html/images/egradle-banner_128x128.png?raw=true)
# Welcome to EGradle Wiki   
## In a nutshell
EGradle is a lightweight, fast and comfortable gradle integration for eclipse

## FAQ
### Why EGradle?
There are other gradle integrations for eclipse (Gradle IDE, Buildship, ...). So why just another one?
EGradle does it in another way than other integrations:
- Console world and eclipse are same: No special imports necessary, no additional classpath behaviours, eclipse natures etc. Just plain gradle usage.
- EGradle ist more or less only a simple UI wrapper for gradle with some extra functions.
- It shall be a simple bridge between eclipse and gradle.
- It has to be fast and simple to use

### What are the features of EGradle?
Please look into [Features overview](https://github.com/de-jcup/egradle/wiki/Features#overview-of-egradle-features)

### What has changed between releases, what's new ?
Please look into [Release history](https://github.com/de-jcup/egradle/wiki/Releases#release-history)

### What does it need to run?
- Eclipse Neon
- Java 8

### What restrictions has EGradle?
- Only one active gradle root project possible at same time
- If you rename your gradle sub projects the launch configurations will not be renamed automatically. Simply change the project names in your launch configurations manually. Because EGradle is lightweight this is a trade off.
- If you rename tests or test methods your 'EGradle Junit Test' configuration will not work anymore and a new one will be auto created. You have to remove the remaining 'zombie' test launch configurations by your own.