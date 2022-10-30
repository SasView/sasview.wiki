Deployment process for conda feedstock is described here
* Fork the https://github.com/conda-forge/sasview-feedstock repo
* Create a git branch for an update, make changes, commit & push to the fork
* Open a Pull Request to the main feedstock


Changes to individual files: 
In meta.yml either build from tagged/released version 
url: https://github.com/SasView/{{ name }}/archive/v{{ version }}.tar.gz
or specific SHA
url: https://github.com/SasView/{{ name }}/archive/2596c259f132ad416b3b377aa4a78366b3d9a809.tar.gz
