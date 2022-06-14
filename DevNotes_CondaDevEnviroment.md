Example for setting up developers enviroment using pip from conda envioremnt.<br>
Note 1: This assumes that you have already installed [anaconda](https://www.anaconda.com/products/distribution)<br>
Note 3: All commands should be executed from terminal<br> 

### Setup conda enviroment:
conda create -n sasview_dev python=3.9

### Activate enviroment
conda activate sasview_dev

### Download requirements file (currently it is in the branch but will be moved to main at some point)
https://github.com/SasView/sasview/blob/env_setup/build_tools/requirements.txt

### Install dependencies: 
pip install -r build_tools/requirements.txt

