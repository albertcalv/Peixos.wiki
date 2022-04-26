# System requirements 
Peixos tracker has been tested using the following specifications: 

* Intel i7-7700 HQ CPU 2.80 
* Memory 8 GB 
* OS : Windows, Mac Os Mojave and Ubuntu 

# Installation 
We recommend the usage of conda environment to use Peixos. Bellow is included instructions to install Anaconda in your system and clone the repository with needed libraries. 

1. Install conda in your OS
Windows Tutorial: https://docs.anaconda.com/anaconda/install/windows/
Linux Tutorial : https://docs.anaconda.com/anaconda/install/linux/
mac OS Tutorial : https://docs.anaconda.com/anaconda/install/mac-os/

2.  Clone Peixos repository from github:

`git clone https://github.com/albertcalv/LYD-Peixos`
`

3. Create a new Conda environment with peixos-env.yml specifications 

`
cd LYD-Peixos
conda env create -f peixos-env.yml
`

4. Activate the environment and install dependencies  

`
conda activate peixos-env
pip install .  
pip install PyQt5
`

5. Run Peixos 

Activate the environment if is not enabled: 

`conda activate peixos-env
`