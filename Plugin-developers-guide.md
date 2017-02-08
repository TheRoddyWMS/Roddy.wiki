This page should give you an idea and proper knowledge to start your own Roddy based workflows.

Initially you should at least read the "Where to start" section. Afterwards you can decide if you want either:

_**"10 minutes of meaty meat"**_ or _**"Get a new Roddy workflow running in 10 minutes"**_

or

_**A full walkthrough**_  

## Where to start

Have you already installed Roddy, a JDK and Groovy? If not:

- Get a Roddy binary from BitBucket
- Get the JDK 1.8.x => Install it and link it to ~/.roddy/runtimeDevel/jdk
- Get the Groovy JDK 2.3.x => Install it and link it to ~/.roddy/runtimeDevel/groovy
- Check if Roddy is running

Before you create a new workflow, you have to decide, which type of workflow you want to create:

- Brawl
- Native
- Java

And if you want to create a new plugin or if you want to use an existing plugin.

Also you need to know how your workflow will be called.

## What next? 10 minutes walkthrough

Click [ 10MinutesOfMeat ]() to follow a quick walkthrough to get a simple workflow running in around 10 minutes.
 
However, this short tutorial will teach you the very basics of Roddy workflows and plugins but will not overwhelm you with too many details. If you think that is not enough, head on to the full walkthrough. 

## What next? Full walkthrough 

### Let Roddy help you...

Call Roddy like this:

```
lang=bash
bash roddy.sh createnewworkflow PluginID[:dependencyPlugin] [native|brawl:]WorkflowID
```

- Set //PluginID// to either an existing or a new Plugin.
- Set //dependenyPlugin// to a parent plugin
- Select if you want a Java, a native (Bash) or a Brawl workflow
- Finally, set the workflows name with at //WorkflowID//

So e.g. create a Java workflow called FirstWorkflow in a plugin called NewPlugin:

```        
lang=bash
bash roddy.sh createnewworkflow NewPlugin FirstWorkflow
```

or e.g. create a Brawl workflow called SecondWorkflow in another plugin and set it to depend on NewPlugin:

```    
lang=bash
bash roddy.sh createnewworkflow AnotherPlugin:NewPlugin SecondWorkflow
```

_**Oh I have something new now... but where is it?**_

Good question, that totally depends on your application ini file and the setup plugin directories. So look up the file and take a look into all configured directories.

### What, if I want to do that by myself?

Sure, you can do that. If you want to create a new plugin, you need to:

- Create the plugin directory
- Create a README file, if you want one. The filename needs to be README.(workflowID).txt
- Create a buildversion.txt file
    * 
- Create a buildinfo.txt file
    * dependson=PluginBase:1.0.24
    * dependson=COWorkflows:current


If you use an existing plugin for the new workflow, you need to create the configuration files by either 

1. copying and modifying an existing configuration or 
2. creating a new configuration or  

### Ok, now let's get to the meat!

#### Short list of development steps
    
You can use the following guideline, which should list all necessary steps in a comprehensive manner.

##### Preparation

1. Create a new workflow extending the Workflow class.
    1. Override the execute method.
    2. Override the createTestdata method if necessary.
2. See if you need to add a custom Process, Project and FileService class by extending either an existing one which is suitable or by extending the corresponding base classes. Lookup the qc or snv workflow for examples.
3. Identify the files and / or file groups which you are using (like i.e. BamFile or BamFileGroup).
    1. If a file type is not available create it by extending BaseFile or FileGroup.
    2. If it is available, check if it has the methods you need (like i.e. BamFile.align()).
4. See if you have all the Tool classes and methods you need (like i.e. Samtools.flagstat()).
    1. These classes actually assemble the parameters and call the cluster jobs.
    2. If they are not available create them. You can always look up existing classes. 
    3. The available methods are kept as small as possible, so you can copy their contents and modify it.
5. Compile the system with "sh compile.sh" and fix errors.
6. Run the workflow with dry runs if it compiled.

#### Testing the plugin    
    
#### Releasing Plugins
    
The dependencies between plugins are currently not managed automatically. The overall procedure to update a plugin is

1. set the parent's parent plugin version in the parent's buildinfo.txt
2. compileplugin, packplugin the parent plugin
3. update the parent's README
4. repackage zip -r ParentPluginName_Version.zip ParentPluginName_Version/
5. set the child plugin's parent-plugin version in the child's buildinfo.txt
6. compileplugin, packplugin the child plugin
7. update the child's README
8. repackage the child with  zip -r ChildPluginName_Version.zip ChildPluginName_Version/
9. run the new plugin version with Roddy in a test analysis and check that the right version is used (you also may want to check that the identity of the workflow scripts in the roddy execution directory)
10. usually the parent plugin versions in the buildinfo.txt files can be reset to the old values (usually 'current').

Upon packplugin the minor number of the buildversion.txt is incremented. The READMEs in the current (no version number) and new versioned plugin directories should be synchronized.

To compile and package a plugin the following commands (adapted to your setting) need to be issued:
```
lang=bash
roddy.sh compileplugin <plugin name> --useconfig=$HOME/.roddy/applicationProperties-devel.ini
roddy.sh packplugin <plugin name> --useconfig=$HOME/.roddy/applicationProperties-devel.ini
```


Make sure you check the output! Error checking by the compile and pack scripts is rudimentary and you will only notice error from the output. Test the plugin!

Check-in the files of the current version, in which the compile script automatically changed the version number.

#### Problems

- Error checking during compilation is rudimentary. Check the output manually.
- The compilation retrieves the plugin directory from the applicationProperties.ini. Make sure the that that path is the right one with the plugins that you want to compile. 
- Avoid commented pluginDirectory fields, because it gets parsed as uncommented.