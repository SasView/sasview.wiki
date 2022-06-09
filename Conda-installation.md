SasView conda package is available for Linux and MacOS (currently Windows is not supported). 

## Basic installation and running
If you have [anaconda](https://www.anaconda.com/) or [miniconda](https://docs.conda.io/en/latest/miniconda.html) installed you may install sasview together with creating environment by:<br> 
`conda create -n sasview -c conda-forge python=3.9 sasview`<br>
This will install all required packages and initiate environment, which can be activated by:<br>
`conda activate sasview`<br>
Finally one starts sasview by running:<br>
`sasview`<br>

## Using GPU
By default GPU drivers are not installed and therefore SasView will be run using CPU only. Unfortunately there is no simple/generic way of installing GPU drivers. One can try installing: `conda install -c conda-forge  pocl`, however there is no guarantee that it would work. We are working on finding proper solution to this problem<br>

## SasView packages on conda-forge repository can be found at this [link](https://anaconda.org/conda-forge/sasview/files)

 


 