This page covers minimum instructions to setup SasView developers envroment. If you run into some issues you may want to visit [this link](http://trac.sasview.org/wiki/DevNotes/DevGuide/CondaDevSetup5.0)

## Step 1 - Install anaconda
Download the latest 64-Bit Python 3.x Installer from ​https://repo.continuum.io/archive/ (e.g. Anaconda3-2020.11-MacOSX-x86_64.pkg or Anaconda3-2020.11-Windows-x86_64.exe) and run it. 

## Step 1.2 - Install Microsoft Visual C++ 14 Build Tools (Windows only)
Some Python packages installed later require the Microsoft Visual C++ 14 build tools. If not already installed, e.g. by the complete Visual Studio, use ​[this link](go.microsoft.com/fwlink/?LinkId=691126&fixForIE=.exe.) to download the Visual C++ 2015 Build Tools directly. That will install Visual C++ 14 without installing Visual Studio. It requires Administrator permissions. 

## Step 2 - Download SasView and sasmodels from github 

```
git clone https://github.com/SasView/sasview.git sasview
git clone https://github.com/SasView/sasmodels.git sasmodels
```