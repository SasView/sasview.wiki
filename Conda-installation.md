SasView conda package is available for Linux and MacOS (currently Windows is not supported). 

## Basic installation and running
If you have [anaconda](https://www.anaconda.com/) or [miniconda](https://docs.conda.io/en/latest/miniconda.html) installed you may install sasview together with creating environment by:<br> 
`conda create -n sasview -c conda-forge python=3.9 sasview`<br>
This will install all required packages and initiate environment, which can be activated by:<br>
`conda activate sasview`<br>
Finally one starts sasview by running:<br>
`sasview`<br>

## Installing OpenCl
By default OpenCl is not installed and therefore SasView will be run using CPU only. However if you have a computer equipped with a GPU card it may be useful to install it in order to profit from the GPU. This can be done from the activated sasview environment by running in the terminal:<br>
`conda install -c conda-forge  pocl`<br>


 


 