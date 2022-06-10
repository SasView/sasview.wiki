Example for setting up developers enviroment using pip from conda envioremnt.
Note 1: This assumes that you have already installed [anaconda](https://www.anaconda.com/products/distribution)
Note 2: All commands are executed from terminal 

### Setup conda enviroment:
conda create -n sasview_dev python=3.9

### Activate enviroment
conda activate sasview_dev

### Install dependencies: 
pip install -r build_tools/requirements.txt

