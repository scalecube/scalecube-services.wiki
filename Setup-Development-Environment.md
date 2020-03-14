## Install build tools
Your require to have the latest stable [Oracle JDK 7](http://java.oracle.com/), latest stable [Apache Maven](http://maven.apache.org/) and [Git](http://git-scm.com/) installed on your machine.

## Setup IDE
ScaleCube project team uses [IntelliJ IDEA](http://www.jetbrains.com/idea/) as the primary IDE, although we are fine with using other development environments as long as you adhere to our coding style.

### Code style
ScaleCube project team uses the latest [google-java-format](https://github.com/google/google-java-format) plugin that reformats Java source code to comply with [Google code style](http://google.github.io/styleguide/javaguide.html).

Follow the [guide](https://github.com/google/google-java-format#intellij-android-studio-and-other-jetbrains-ides) to install the latest version of the plugin in your IDEA. 
* Make sure you installed the latest version of the `google-java-format` plugin, reinstall it if needed. 
* Remove all old schemes related to it (`IntelliJ IDEA→Preferences→Editor→Code Style→Java→Show Scheme Actions→Delete...`).
* Don't forget about the import ordering, that requires download the IntelliJ Java Google Style [file](https://raw.githubusercontent.com/google/styleguide/gh-pages/intellij-java-google-style.xml) (save as file) and import it in your IDEA `IntelliJ IDEA→Preferences→Editor→Code Style→Java→Show Scheme Actions→Import Scheme`. And restart your IDEA to make sure that changes will be applied.