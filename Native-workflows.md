Native workflows


***
```diff
- NOTE: This is the extracted description of the original task and is not final. It will not work!
```
***

# Preliminaries:

It is currently implemented for PBS/qsub
Do not use qsub by piping commands to it. Use script and call them with qsub.
Z. If you use something like Snakemake, be sure to configure it to local PBS; However, this is not yet supported.

Remarks:
There are several variables passed by Roddy:
CONFIG_FILE which contains the workflow / job configuration
ANALYSIS_TOOLS which points to the (new) directory with your scripts

For Bash (and possibly also for other languages as well.)

# [Preparation]

Put everything to one directory into one of your plugin folders. Naming schemes of Roddy apply [WorkflowName]_[Version:Major.Minor.Build-Revision]
Create a script which calls your workflow and name it runWorkflow_PBS.sh or rename your workflow script to it.
2.a As soon as e.g. lsf or sge is supported, different names would be runWorkflow_SGE or runWorkflow_LSF

If you have a Bash based configuration file, create a script analysisConfiguration.sh and source it in or rename your configuration file to it.
In case your workflow needs dependencies to other workflows / plugins, you have to create a buildinfo.txt file
In case you want Roddys pack method to work, you also might want to create a buildversion.txt file.
[Import by Roddy]

With these changes, Roddy is able to load your workflow.
4.a Roddy will create some sort of intermediate directory in ~/.roddy/intermediatePlugins, which you could use later after it was first imported.
4.a.1 The directory will contain the normal Roddy plugin structures, a basic configuration file and every file which was formerly in your directory.

# [Running it]

Configure your project

Run with roddy run