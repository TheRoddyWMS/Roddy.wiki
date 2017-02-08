If you want to try out Roddy, you can download our example workflow. The workflow is wrapped inside a Docker container and you can use it to test some Roddys functionality in a controlled environment. The workflow itself is used for somatic small indel calling. It is based on Platypus and accepts paired control and tumor BAM files. Output files are in VCF format.

# Installation

Make sure, you have a running Docker environment! 
Open the [de.NBI](https://www.denbi.de) / [HD-HuB](https://www.hd-hub.de) **[ownCloud repository](https://owncloud.hd-hub.de/index.php/s/3OSHDIY1STzX6Lu/)**

Download the Docker images: 
* The base image for our example: roddybaseimage.tar.gz
* The workflow image itself: roddyplatypus.tar.gz

and import them into your Docker environment.

Also download:
* The workflow dependencies: PlatypusIndelCallingWorkflowDependencies.tar.gz
* The scripts to run the workflow: PlatypusIndelCallingBundle.tar.gz

Create unpack the scripts file. The bundle directory will be created.
Unpack the dependencies file and move the folder dependenciesPlatypusIndel/ to the bundle directory.


Now you are nearly prepared and only need files which you can analyse. For this example, you will need a control and a tumor bam file plus their index files. The bam files need to be aligned with BWA (we used versions >= 0.7.8) against hs37d5 and duplication marking should be turned on.

# Example usage

The docker container uses a slighty simplified Roddy syntax. Head into the extracted bundle directory. There you will finde the roddy.sh script.

# GUI usage



# References
[Platypus]()
[Annovar]()
[dbSNP]()
[BWA]()