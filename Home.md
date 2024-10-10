# Welcome to the craftercms-intellij-plugin wiki!

This plugin facilitates working on CrafterCMS projects using IntelliJ IDEA.

As of creation (October 10, 2024) this is being developed by an InteliJ Plugin rookie so progress will be slow. Help is welcome!

# Feature wish list

## First Priority

* Recognition of project structure, including
  * appropriate modules for each area in the project structure
  * support for relative paths and includes per CrafterCMS's structure
  * recognition of Crafter CMS plugins
* Automatic dependency imports based on CrafterCMS version
* Pre-configured step-through debugging
* freemarker scriting context awareness
* groovy scripting context awareness
* Figure out how to write this plugin in Java as opposed to Kotlin

## Second priority
* Sync with "remote" crafter instance to allow working on projects outside the "sandbox" folder (affects step-through debugging)
* Crafter CMS Plugin creation facilitation (i.e. make it easier to build a new crafter plugin)
* Crafter CMS Marketplace integration (pull marketplace plugins into your repo, publish to marketplace)