## Development model

For development we follow the standard git flow with feature branches getting merged into the develop branch and merge into master branch upon release. Occasionally, we also make urgent or interims releases from the develop branch.

Please take a look at our short list of [[ Code guideline | https://github.com/eilslabs/Roddy/wiki/Code-guidelines ]]

## Roddy versioning scheme

Roddy version numbers consist of three entries: [major].[minor].[build]. These are added to the repository for releases. 

The [major] entry is used to mark huge changes in the Roddy core functions. Backward compatibility is most likely not granted and Roddy will not execute plugins built with different [major] versions.

The [minor] entry marks smaller changes which might affect your plugin. Backward compatibility might be affected and Roddy will warn you when a plugin was built with another [minor] version. Only decrease this value, when you increase the [major] version.

The [build] number is automatically increased when Roddy is packed or compiled. You should only lower the build number, if you increase either the [major] or [minor] version.

The combination of [major].[minor] can somehow be seen as the API level of Roddy. For a "full API level" the plugin versions of "PluginBase" and "DefaultPlugin" need to be considered as well.  

If we have to maintain old plugin version with bugfixes or feature backports for specific projects in production, then we extend the tag to a full branch called "ReleaseBranch_$major.$minor.$build" and tag the subversions with a "-$revision" suffix. 

Below, you'll find, how things are (or are supposed to be) handled in git.

## How to get started

Have you already checked out the [[ installation guide | Installation guide ]]? If not, please do so and do not forget to use the developer settings instead of the user settings.

### Repository Structure

* ./
 * roddy.sh top-level script
 * built Roddy.jar, PluginBase.jar, DefaultPlugin.jar
* ./RoddyCore
 * buildversion.txt: current buildversion
 * Java/Groovy sources
* dist/bin
 * current/ and $major.$minor.$build-$revision/ release directories
* dist/plugins
 * plugin installation directory always search for plugins and containing the DefaultPlugin and PluginBase plugins
* dist/runtimeDevel
 * groovy/, groovy-$major.$minor.$build, jdk, jre, jdk$major.$minor.$build_$revision directories. These are usually links to a central installation. The unversioned directories are only used for Roddy 2.2 and before.

## Compiling Roddy

Currently, the compilation & packaging is implemented in the top-level roddy.sh script that itself calls a number of scripts in the dist/bin/current/helperScripts directory. On the long run we will probably implement a Gradle-based re-implementation of the workflow.

Compiling Roddy is easy:

```
lang=bash
bash roddy.sh compile
```

Will compile a new "current" version.

## Packing Roddy

Similar to compile, Roddy has a pack option:

```
lang=bash
bash roddy.sh pack
```
**pack** will create a new version directory and zip file in dist/bin. Both can be used to distribute Roddy.

## Where should I look first? How is Roddy organized?

Well, that heavily depends on what you want to do. Here we can give you a quick overview on the more important classes. Roddy itself is Java and Groovy based, so before you get into the code, please be aware, that you need profound Java knowledge.
 
### Package structure

### Important classes

### Core concepts

#### Run / Rerun / Testrun

#### Loading configuration files

#### Initializing plugins

## Git / Tags / ReleaseBranches

We basically use the master/develop Branches model. The *master* branch contains the stable sources wheres the *develop* branch contains all the latest changes. Packaged versions can be tagged in both branches. 

{F2520, width=100%}

The difference between tags in master and develop is, that master based tags are "final" / stable. Develop based tags are marked with a b or d at the end so e.g.

master: 1.1.20 would be 1.1.20b in develop.

develop based tags can also be safely deleted. Only master based tags / versions are supposed to get published.

In addition to the master based tags, there will be release branches. They will be created, if bugfixes for a specific release are neccessary. Ongoing releases out of the release branch are marked with revision numbers. So e.g. for 1.1.20. the first release branch would be ReleaseBranch_1.1.20-r1, the second ReleaseBranch_1.1.20-r2 and so on. Take a look at the image above, it might clarify things.

## Coding Guidelines

The coding guidelines, such as naming conventions, code style, assumptions, etc. are collected it [[ this | Code_guidelines ]] document.