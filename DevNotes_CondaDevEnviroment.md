Example for setting up developers enviroment using pip from conda envioremnt.<br>
Note 1: This assumes that you have [anaconda](https://www.anaconda.com/products/distribution) and [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) installed<br>
Note 3: All commands should be executed from terminal (`Terminal` on OSX and Linux and `Anaconda Prompt` on Windows)<br> 

### Setup conda enviroment:
conda create -n sasview_dev python=3.9

### Activate enviroment
conda activate sasview_dev

### Copy contents of the file and save it as requirements.txt. 
https://github.com/SasView/sasview/blob/env_setup/build_tools/requirements.txt

### Then change to the folder you saved requirements.txt in and install dependencies: 
pip install -r requirements.txt

### Clone sasview and sasmodels repose
git clone https://github.com/SasView/sasview.git<br>
git clone https://github.com/SasView/sasmodels.git

### Install sasmodels and sasview
Go to sasmodels and sasview folders (separetly) and run:<br>
python setup.py install 


