# Frequently asked questions

### Q: Roddy cannot find files, though they are there

A: Did you configure Roddy to use the LocalExecutionService? If so, please go on and change it to SSHExecutionService.
File access is handled differently with the SSH implementation. In some cases and under some conditions, the file access
using the Java classes does not work properly. Switching to SSH in your ini file normally works.

Be sure to check your wildcards. If you use wildcards and Bash can find files with the same pattern in your working directory, Bash will resolve the wildcards and Roddy might not find the right files!

If you want to submit all datasets, use [ALL] as the dataset identifier.

### **Q: My project does not allow me to set access rights**

A: Set the following configuration value to false: outputAllowAccessRightsModification
```
lang=xml
        <!--<cvalue name='outputAllowAccessRightsModification' value='false' type="boolean"/>-->
```

### **Q: What to do, if I want to adapt a tools resource settings?**

A: Roddy offers you the possibility to override a tool without changing the i/o parameters. 
First, you have to find out, which tool you want to change. If the called script is named like e.g. //TOOL_READ_BINS// in your runtimeConfig.sh, then it's translated to the Roddy internal id: //readBins//. If you have your id, you can use Roddy to get the analysis XML file of your project with e.g.

```
lang=bash
bash roddy.sh printanalysisxml testProject@exampleAnalysis ...
```

Roddy will then print out your workflow / analysis configuration to the console. So if you have your tool like this:

```
lang=xml
        <tool name='readBins' value='readBins.sh' basepath='example'>
            <resourcesets>
                <rset size="m" memory="0.005" cores="4" nodes="1" walltime="3"/>
                <rset size="l" memory="0.05" cores="4" nodes="1" walltime="6"/>
                <rset size="xl" memory="1.05" cores="8" nodes="1" walltime="12"/>
            </resourcesets>
            <input type="file" typeof="de.dkfz.b080.co.files.BamFile" scriptparameter="FILENAME"/>
            <output type="file" typeof="de.dkfz.b080.co.files.CoverageTextFile" scriptparameter="OUTFILENAME"/>
        </tool>
```

then you can insert **overrideresourcesets="true"**. Be aware to omit the input and output parameters for the tool (they will be ignored)!

```
lang=xml
        <tool name='readBins' value='readBins.sh' basepath='example' overrideresourcesets="true">
            <resourcesets>
                <rset size="l" memory="2" cores="16" nodes="1" walltime="32"/>
            </resourcesets>
        </tool>
```

That's it. Now only the required resources are changed (old resources are thrown away!)

### Q: I want to debug my scripts, what can I set in my XML?

There are some options available, you can use the following snippets to enable and disable BASH debugging features (default values are set as value)
```
lang=xml
        <cvalue name='debugOptionsUsePipefail' value='true' type="boolean" description="set -o pipefail" />
        <cvalue name='debugOptionsUseVerboseOutput' value='true' type="boolean" description="set -v" />
        <cvalue name='debugOptionsUseExecuteOutput' value='true' type="boolean" description="set -x" />
        <cvalue name='debugOptionsUseUndefinedVariableBreak' value='false' type="boolean" description="set -u" />
        <cvalue name='debugOptionsUseExitOnError' value='false' type="boolean" description="set -e" />
        <cvalue name='debugOptionsParseScripts' value='false' type="boolean" description="set -n" />
        <cvalue name='processOptionsQueryEnv' value='false' type="boolean" description="env" />
        <cvalue name='processOptionsQueryID' value='false' type="boolean" description="id" />

```
