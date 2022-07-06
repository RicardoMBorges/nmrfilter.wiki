This is a tutorial for running NMRfilter in NMRBox (https://nmrbox.nmrhub.org/)

Open a terminal and run the following commands:

1. python3 -m venv _environment_name_
    
    1.a. _environment_name_  is a name of your choosing

    1.b. This will create a Python virtual environment in the folder called  "_environment_name_" and "_environment_name_" should be changed to whatever name the user would like to call it.

 2. cd _environment_name_/bin
    source activate

    2.b. this will change the prompt to start with (_environment_name_) and activate the virtual environment

    2.c. use deactivate to bring it back outside the _environment_name_

3. pip install --upgrade pip

    3.a. this will upgrade pip

4. pip install jupyter
    4.a. this will install jupyter in the virtual environment _environment_name_

5. change the directory to wherever you want to run the Jupyter Notebook if desitred or just run from the virtual environment itself.
   jupyter notebook

    5.a. this will run jupyter notebook inside firefox

    5.b. jupyter notebook /home/nmrbox/_user_name_

Note:  run  "pip install package_name" to install missing packages 

After all that:
1. Open terminal

2. cd environment_name/bin
   source activate
   jupyter notebook /home/nmrbox/_user_name_
*Change the _user_name _so that Jupyter Notebook opens in a useful location

Packages used by NMRfilter:
* pip install pandas
* pip install configparser
* pip install os
* pip install subprocess
* pip install igraph
* pip install louvain
* pip install rdkit
* pip install click
* pip install cirpy
* pip install sklearn
* pip install pubchempy
* pip install numpy==1.20.0
* pip install numba==0.53.1 (to run with numpy==1.20.0)
* pip install torch
* pip install tqdm

OBS: The Notebook (nmrfilter.ipynb) should be opened from the nmrfilter-master directory (downloaded from github.com/stefhk3/nmrfilter) and all projects should be organized inside another directory nmrfilterprojects (as shown here github.com/stefhk3/nmrfilterprojects).
* main directory
> * nmrfiler-master
> * nmrfilterprojects
>> * project_1 (e.g. brugmansiaAlkaloids_DL)
>>> * the required files are inside project_1: peak list (realspectrum.csv); SMILES structures of the candidates (testall.sdf); and candidate names (testallnames.txt)