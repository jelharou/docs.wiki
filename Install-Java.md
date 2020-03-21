On Ubuntu (WSL)


## Install OpenJDK
> sudo apt install openjdk-11-jdk


## Install AdoptOpen JDK

1. Import the official AdoptOpenJDK GPG key by running the following command:
> wget -qO - https://adoptopenjdk.jfrog.io/adoptopenjdk/api/gpg/key/public | sudo apt-key add -

2. Import the AdoptOpenJDK DEB repository by running the following command:

> sudo add-apt-repository --yes https://adoptopenjdk.jfrog.io/adoptopenjdk/deb/

3. Refresh your package list with 
> sudo apt-get update 

4. install your chosen AdoptOpenJDK package. For example, to install OpenJDK 11 with the HotSpot VM, run:
> sudo apt-get install adoptopenjdk-11-hotspot