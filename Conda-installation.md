SasView conda package is avaialable for Linux and MacOS (currently Windows is not supported). 

## Basic installation and running
If you have [anaconda](https://www.anaconda.com/) or [miniconda](https://docs.conda.io/en/latest/miniconda.html) installed you may install sasview together with creating enviroment by:<br> 
`conda create -n sasview -c conda-forge python=3.9 sasview`<br>
This will install all required packages and iniate enviroment, which cab be activated by:<br>
`conda activate sasview`<br>
Finally one start sasview by running:<br>
`sasview`<br>

## Installing OpenCl
By default OpenCl is not installed and therefore SasView will be run using CPU only. However if you have as many computers are equiped with quite powerful GPU card it may be useful to install it. It can be done from activated enviroment by running in the terminal:<br>
`conda install -c conda-forge  pocl`<br>


 


 