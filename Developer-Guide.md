## Development model

For the development of Roddy, we use a system adapted from the mainline model. This means, we normally do not create specific branches or tags for versions. But to keep things sorted and clear for the user, we "pack" fixed versions of Roddy from time to time. This way, it is guaranteed, that you can always fall back and use a stable version of Roddy at any time! This switch is done in one line within your application properties file. You can even use different Roddy version for different projects.

## Roddy versioning scheme

Roddy version numbers consist of three entries: [major].[minor].[build]

The [major] entry is used to mark huge changes in the Roddy core functions. Backward compatibility is most likely not granted and Roddy will not execute plugins built with different [major] versions.

The [minor] entry marks smaller changes which might affect your plugin. Backward compatibility might be affected and Roddy will warn you when a plugin was built with another [minor] version. Only decrease this value, when you increase the [major] version.

The [build] number is automatically increased when Roddy is packed or compiled. You should only lower the build number, if you increase either the [major] or [minor] version.

The combination of [major].[minor] can somehow be seen as the API level of Roddy. For a "full API level" the plugin versions of "PluginBase" and "DefaultPlugin" need to be considered as well.  

Below, you'll find, how things are (or are supposed to be) handled in git.

## How to get started

Have you already checked out the [[ project_repository/roddy/manual/InstallationGuide | Installation guide ]]? If not, please do so and do not forget to use the developer settings instead of the user settings.

## Compiling Roddy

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

//pack// will create a new version directory and zip file in dist/bin. Both can be used to distribute Roddy.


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

The coding guidelines, such as naming conventions, code style, assumptions, etc. are collected it [[ /w/project_repository/roddy/manual/coding_guide/ | this ]] document.