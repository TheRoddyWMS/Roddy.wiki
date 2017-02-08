## Roddy 2.3

1. Clone the repo
2. For mere execution you can install the Java Runtime Environment in _dist/runtimeDevel/_. For development set up the groovy-2.4.7 and jdk1.8.0_$revision (currently we use $revision >= 121) in the _dist/runtimeDevel/_ directory.
3. Optionally unpack one or more of the release zips in _dist/bin/_ directory. 


## Roddy 2.2

Roddy 2.2 and 2.3 can be co-installed in a Roddy 2.3 base installation. For this purpose you install Roddy 2.3 as described above. Roddy < 2.3 cannot handle plugin versions and requires [[ http://repo1.maven.org/maven2/org/codehaus/groovy/groovy-binary/ | Groovy 2.3.x]] to be installed in the _dist/runtimeDevel/_ directory. Additionally, you also need to set up the _jre/_ directory (and the _groovy/_ and _jdk/_ directory) without version numbers -- maybe as links into the versioned directories.

## Test your installation

Head over to the Roddy directory and do

```
lang=bash
bash roddy.sh
```

If everything is properly done, Roddy will print its help screen.
