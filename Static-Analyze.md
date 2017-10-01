# PMD

## Maven PMD plugin

For use pmd static analyzer in pom.xml added [maven-pmd-plugin](https://maven.apache.org/plugins/maven-pmd-plugin/) and use [rulesets](https://pmd.github.io/pmd-5.6.1/pmd-java/rules/index.html). This plugin add goal pmd:check and run it when maven execute build. Result of checks you can see in {project_base_dir}/{module_dir}/target/site/pmd.html.

## IntelliJ PMD integration plugin

For IntelliJ exist pmd integration plugin. You can install it from standard repository.

* Open "File" -> "Settings" -> "Plugins" and press button "Browse repositories...".
* Type "PMDplugin" in the search string.
* Select and install "CheckStyle-IDEA" plugin.
* Restart IntelliJ



# FindBugs