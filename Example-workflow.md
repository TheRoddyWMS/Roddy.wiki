If you want to try out Roddy, you can download our example workflow. The workflow is wrapped inside a Docker container and you can use it to test some Roddys functionality in a controlled environment. The workflow itself is used for somatic small indel calling. It is based on Platypus and accepts paired control and tumor BAM files. Output files are in VCF format.

# Installation

Make sure, you have a running Docker environment! 
Open the (denbi / HD-HuB)[https://www.hd-hub.de] (owncloud repository)[https://owncloud.hd-hub.de/index.php/s/3OSHDIY1STzX6Lu/]
Download the Docker images: 
(roddybaseimage)[https://owncloud.hd-hub.de/index.php/s/3OSHDIY1STzX6Lu/]
(platypusIndelCalling)[https://owncloud.hd-hub.de/index.php/s/3OSHDIY1STzX6Lu/]
and the:
(dependencies)[https://owncloud.hd-hub.de/index.php/s/3OSHDIY1STzX6Lu/PlatypusIndelCallingWorkflowDependencies.tar.gz]
(scripts bundle)[https://owncloud.hd-hub.de/index.php/s/3OSHDIY1STzX6Lu/]

Import the Docker images
Create an output directory

# Example usage



# GUI usage



# References
(Platypus)[]
(Annovar)[]
(dbSNP)[]