# Virtual Refactoring Hackathon II: June, 2026

## General organization:
During the hackathon we will primarily focus on work related to the data refactoring project. This is the second of, what is hoped to be four, quarterly hackathons dedicated to this project.

Dates will be selected based on the results of a [Doodle Poll](https://doodle.com/group-poll/participate/e7yxvQBb).

## Hackathon rules: 

* Two or three days will be dedicated to working on the refactor project.
* Two daily check-ins are planned, the first at 13:00 UTC (9 am EDT, 2 pm GMT, 3 pm CEST) and the second at 17:00 UTC (noon EDT, 5 pm GMT, 6 pm CEST) via the usual Zoom link.
* Communication can be done through the SasView slack channel (#code-camp), or through the usual zoom link.
* All work should be based off the refactoring branches in [sasdata](https://github.com/SasView/sasdata/tree/refactor_24) and [sasview](refactor_24)

## Initial planning session
* An initial planning session will be scheduled leading up to the hackathon to plan and assign work packages.

## Work packages and assignments
* https://github.com/SasView/sasdata/blob/refactor_24/sasdata/sasdata_design_decisions.rst
* Potential Work Packages:
  * SasView:
    * Undo stack planning and design (http://github.com/orgs/SasView/discussions/2951) - Piotr Rozycko
    * Data Explorer data/plot/trend/perspective representations
    * Plotting refactor integration - https://github.com/SasView/sasview/tree/refactor_24_plotting_refactor_integration_rebase
    * HDF file loader interface (general loader for any HDF file) - Paul Butler
    * ASCII file loader interface (fix and/or document issues found in testing) - Paul Butler - 2D DAT files still in question - https://github.com/SasView/sasview/issues/3533
    * MuMag data handling - The base work is in https://github.com/SasView/sasview/tree/refactor24-data-explorer
    * Slicer front-end
  * SasData:
    * Data loaders (ensure all are working) - Paul Butler
    * Data Trends (finalize) - Miguel Gonzalez
    * Slicing backend - Jeff Krzywon
    * SasData refactor API: https://github.com/SasView/sasdata/tree/sasview-database - Jeff to fix rebase issues
  * SasModels:
    * SasData integration (remove built-in data objects)

## Active branches
* SasData
  * Main refactoring branch: https://github.com/SasView/sasdata/tree/refactor_24
  * SasData refactor API: https://github.com/SasView/sasdata/tree/sasview-database - Rebase issues (Jeff to look at and maybe merge it)
* SasView
  * Main refactoring branch: https://github.com/SasView/sasview/tree/refactor_24
  * HDF5 file viewer: https://github.com/SasView/sasview/tree/3011-hd5-file-viewer
  * Plotting refactor (integration rebased to refactor): https://github.com/SasView/sasview/tree/refactor_24_plotting_refactor_integration_rebase
  * Plotting refactor (subplots): https://github.com/SasView/sasview/tree/plotting_refactor_integration_add_plotwidget_as_subwindow
  * Plotting refactor (perspective plots): https://github.com/SasView/sasview/tree/plotting_refactor_integration_add_fixedTabs
  * Data Explorer: https://github.com/SasView/sasview/tree/refactor24-data-explorer