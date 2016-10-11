### Why EGradle?
There are other gradle integrations for Eclipse (Gradle IDE, Buildship, ...). So why just another one?
EGradle does it in another way than other integrations:
- Console world and Eclipse world are same.
No special imports necessary, no additional classpath behaviours, eclipse natures etc. Just plain gradle usage.
- EGradle ist more or less only a simple UI wrapper for gradle with some extra functions.
- It is a simple bridge between eclipse and gradle.
- It is fast and simple to use
- It is comfortable and saves time

### What are the features of EGradle?
Please look into [Features overview](https://github.com/de-jcup/egradle/wiki/Features#overview-of-egradle-features)

### What has changed between releases, what's new?
Please look into [Release history](https://github.com/de-jcup/egradle/wiki/Releases#release-history)

### What does it need to run?
- Eclipse Neon
- Java 8

### I get no updates from Eclipse Marketplace - how can I fix this?
- Check your proxy configurations working (simply try to open Eclipse Marketplace integration, when it works fine, otherwise change your proxy settings in preferences)
- Search for 'egradle' inside Eclipse Marketplace - look at the announced version. If it has a higher version number than your installed one, normally a Help->Check for updates should install the update. If this does not work, please uninstall EGradle (Help->Installation Details->Installed Software + select "EGradle" + Uninstall...) and do a fresh install in Eclipse Marketplace

### What restrictions has EGradle?
- Only one active gradle root project possible at same time
- If you rename your gradle sub projects the launch configurations will not be renamed automatically. Simply change the project names in your launch configurations manually. Because EGradle is lightweight this is a trade off.
- If you rename tests or test methods your 'EGradle Junit Test' configuration will not work anymore and a new one will be auto created. You have to remove the remaining 'zombie' test launch configurations by your own.