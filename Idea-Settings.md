The place to store Idea setup related things.

(IMPORTANT) There are different ways, how you can setup your Roddy environment. However, there are some basic rules like e.g. library names and settings, which are shared between users. So it is important, that you follow these guidelines, when applicable! We set up libraries on a global level and just make sure, that the library names don't change.

We generally work the following global or project-local libraries:

| ** Lib ** | Path(s) | Used by e.g. |
| roddyBundledLibraries | {RoddyDir}/dist/bin/current/libs | RoddyCore, Plugins |
| roddy | {RoddyDir}/dist/bin/current/Roddy.jar | Plugins |
| PluginBase | {RoddyDir}/dist/plugins/PluginBase/PluginBase.jar | Plugins |
| DefaultPlugin | {RoddyDir}/dist/plugins/DefaultPlugin/DefaultPlugin.jar |  Plugins |

If you want to work with different versions of RoddyCore in parallel, e.g. to backport bugfixes, it is advisable to connect all relevant repositories as modules into a new project for the desired Roddy version and make keep all libraries, like roddy and roddyBundledLibraries, project-local, to prevent interference between different Idea projects.

# Roddy library settings

For Roddy itself, you need one library: **roddyBundledLibraries**

# Plugin settings

Plugins normally need all libraries. We could create a big library, but we think, it might be more clear, if we keep the above mentioned libraries.
So add all the above libraries to your project dependencies.

(NOTE) If you debug Roddy or a plugin, you might want to add the src folders for the different jar files. The jar files themselves don't contain src files. Adding the source paths ("Project Structure" -> "Global Libraries" -> select library name -> "+" -> select the path with the sources) to seamlessly jump during the debugging between the module and global library code.

(NOTE) If you have a bigger project map, where plugins depend on each other, you can also set dependencies between different modules. However, keep in mind, that you always need all dependent modules in one project map.

# JDK / Groovy settings

Ok this is mostly about JDK settings, groovy is taken from roddyBundledLibraries.
We use JDK entries like the following

| **JDK** |
| jdk1.7.0_45 |
| jdk1.8.0_72 |
| jdk1.8.0_77 |

and so on. 

(IMPORTANT) Ideally, if you hear of a new JDK version. Install it and create the JDK entry before you open a Roddy project. Sometimes Idea get's confused when you do it after you loaded a Roddy project.