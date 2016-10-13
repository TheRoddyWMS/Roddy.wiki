IMPORTANT: This document is outdated and only for Roddy 2.2.x. Please use the ngs_share version where applicable or ask us for further info.

To get Roddy up and running, you need to do three things:

1. Clone Roddy from its Phabricator repository
```
lang=bash
git clone https://tbi-cb14.inet.dkfz-heidelberg.de/diffusion/RODDY/Roddy.git
```


2. Download either [[ http://www.oracle.com/technetwork/java/javase/downloads/index.html | JRE 1.8.x ]] if you only want to use Roddy or download [[ http://www.oracle.com/technetwork/java/javase/downloads/index.html | JDK 1.8.x ]] if you are a developer
3. Head to this  [[ http://repo1.maven.org/maven2/org/codehaus/groovy/groovy-binary/ | Groovy repository]] and download the latest 2.3.x branch.

After downloading things, create the following directory ~/.roddy/runtime, or if you are a developer ~/.roddy/runtimeDevel and unpack Groovy and Java to the freshly created directory.

Head over to the Roddy directory and do
```
lang=bash
bash roddy.sh
```

If everything is properly done, Roddy will print its help screen.


