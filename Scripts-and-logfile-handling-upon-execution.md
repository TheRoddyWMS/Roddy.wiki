When you run Roddy and use it to submit jobs. Roddy will create a range of files on the target file system. This page will show you which files will be treated, where they are located and how they are handled internally.

# First part: For those users amongst you

Most important for you as a user will be the execution directory. This particular directory is created for every dataset upon each run or rerun (if there were started jobs). If you run Roddy, the directory will be printed for your convenience:

```
lang=bash
Creating the following execution directory to store information about this process:
	/home/heinold/temp/roddyLocalTest/testproject/rpp/H027-N063/roddyExecutionStore/exec_160421_120423573_heinold_genome
```

If you want to get the exact path later on, you can use Roddy to query the latest status of a dataset with `checkworkflowstatus`

```
lang=bash
[outDir]: /home/heinold/temp/roddyLocalTest/testproject/rpp
Dataset                 State     #    OK   ERR  User      Folder / Message
A100                    UNSTARTED 0    0    0    Not executed (or the Roddy log files were deleted).
```

The execution directory contains log files, a reference to the used script files and many other files which might be helpful, if you encounter errors or just want to see what happened.

In addition to the execution directory, there is another important (but hidden) directory. If you look for hidden files in your results folder, you will see a directory and a file:
```
lang=bash
-rwxrwx---  1 heinold B080       11K Apr 21 12:10 .roddyExecCache.txt
drwxr-xr-x 39 heinold B080-ICGC  12K Apr 21 12:10 .roddyExecutionDirectory
```
More about this later.

## Contents of the execution directory


## Contents of the hidden files

As Roddy is file based and access to the file system can be a tedious procedure, we want to minimize file access from within Roddy. For this, we have the file .roddyExecCache for every project result folder. It contains entries for previous run like the folder, the executing user and the executed analysis:

```
lang=bash
/home/heinold/temp/roddyLocalTest/testproject/rpp/recurrence/roddyExecutionStore/exec_160323_160954871_heinold_rdw,rdw,heinold
/home/heinold/temp/roddyLocalTest/testproject/rpp/H027-N063/roddyExecutionStore/exec_160421_120423573_heinold_genome,genome,heinold
```
If you delete this file, Roddy itself will not have the possibility to know about all the previous runs. This is a dedicated caching mechanism and must be kept.

The hidden .roddyExecutionDirectory contains: Scripts! As the previous mentioned file, it is there for caching. We try too keep the used space as low as possible so this is, why we only copy scripts to this folder, when they change:

```
lang=bash
-rwxrwx--- 1 heinold B080-ICGC 4,1K Mai 28  2015 cTools_COWorkflows:1.1.3_devel_151007_111031847.zip
-rwxrwx--- 1 heinold B080-ICGC  39K Mai 28  2015 cTools_COWorkflows:1.1.3_tools_151007_111031847.zip
-rwxrwx--- 1 heinold B080      4,1K Nov  5 18:02 cTools_COWorkflows:current_devel_151105_180343602.zip
-rwxrwx--- 1 heinold B080       39K Jun 11  2015 cTools_COWorkflows:current_tools_151105_180343602.zip
drwxrwx--- 3 heinold B080-ICGC 4,0K Okt  7  2015 dir_cTools_COWorkflows:1.1.3_devel_151007_111031847.zip
drwxrwx--- 3 heinold B080-ICGC 4,0K Okt  7  2015 dir_cTools_COWorkflows:1.1.3_tools_151007_111031847.zip
drwxrwx--- 3 heinold B080      4,0K Nov  5 18:06 dir_cTools_COWorkflows:current_devel_151105_180343602.zip
drwxrwx--- 3 heinold B080      4,0K Nov  5 18:06 dir_cTools_COWorkflows:current_tools_151105_180343602.zip
-rw-r--r-- 1 heinold B080      3,5K Mär 23 15:40 zippedAnalysesMD5.txt
```
So what you can see above are several zip files named after their parent plugin. Also you can see the extracted zip files in their own directories. Finally, the last file contains some sort of md5 sums for each zip file. Before the files are copied to the remote site, Roddy will check the content of this file with your local scripts. You can check, how this works, when you take a look at the developer part.

```
lang=bash
roddy_compressedArchive_analysisTools_pluginID_roddyTools_150206_133749210.zip:bfdf41a820fc22dbe35ef76f3e51df30
roddy_compressedArchive_analysisTools_pluginID_roddyTests_150206_133749210.zip:59d6aa782859f5a421f65082598bec6b
roddy_compressedArchive_analysisTools_pluginID_roddyTests_150206_13394417.zip:a67ec40d37df4e1d267c1b18bfdfbc81
roddy_compressedArchive_analysisTools_pluginID_roddyTools_150206_140158877.zip:f8b68f46a8d7b5d590e99e1ef4da2837
```
You see, the lines in zippedAnalysesMD5.txt contain the name of the zip file and the md5sum which is used by Roddy.
(NOTE) The md5sum here is not the md5sum of the archive! See the later explanation.

# Second part: You think you're a developer, aren't you?

Here we will describe the methods and code parts which lead to the creation of all the mentioned files and folders.

## .roddyExecutionDirectory - The folder that contains the tools

As described above, this folder contains a central copy of tool folders for used plugins. These folders are then linked to the created execution directories.

How is this working:

  # When you fire up a run, the class de/dkfz/roddy/execution/io/ExecutionService.groovy will be called with writeFilesForExecution()
    - This method is responsible to create files and folders which are needed for a Roddy run.
    - The method also calls copyAnalysisToolsForContext()
  # copyAnalysisToolsForContext()
    # The method collects all used plugins
    # It then collects all available tool folders (listOfFolders) for all plugins
    # All folders in listOfFolders are then compressed and a file containing some sort of md5 sum is created for it.
      - Note, that The md5 sum is not calculated over the zip file! The used method is described below.
    # It is checked, if the file exists on the remote site (the .roddyExecutionDirectory)
      - For that, the remote site archived md5 table is read out and afterwards compared to the local file. If the md5 is not in the file, it is considered as missing.
      - If the md5 was found in the list, the remote file is checked for existence and if it is uncompressed.
    # If the archive is not existing in the target directory, it will be copied, an entry will be appended to the md5 list file and it will get extracted




        



