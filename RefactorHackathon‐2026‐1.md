Virtual Refactoring Hackathon I: Mar 13-17, 2026

## General organization:
During the hackathon we will primarily focus on work related to the data refactoring project. This is the first of, what is hoped to be four, quarterly hackathons dedicated to this project.

Dates were selected based on the results of a [Doodle Poll](https://doodle.com/group-poll/participate/eEQD88We).

## Hackathon rules: 

* The first day, Friday, March 13, will be a meeting a planning day.
* Monday, March 16 and Tuesday, March 17 will be dedicated to work, with no daily meetins planned.
* Communication can be done through the SasView slack channel (#code-camp), or through the usual zoom link.
* All work should be based of the refactoring branches in [sasdata](https://github.com/SasView/sasdata/tree/refactor_24) and [sasview](refactor_24)

## Initial planning meeting
* An initial planning meeting is set for February 6, 2026, at 9 am EST/2 pm GMT/3 pm CET via zoom. During the meeting, we will discuss the current status of the project, the most pressing needs for the project, and start to devise work packages people can tackle during the hackathon.
* [Agenda](https://github.com/SasView/sasview/wiki/DevNotes_06Feb2026_Technical)

## Final planning session
* Friday, March 13: 14:00 UTC (10:00 EDT, 14:00 GMT, 15:00 CET) (via Zoom)

## Work packages and assignments
* Potential Work Packages (As of Feb. 27, 2026):
  * SasView:
    * Undo stack planning and design (http://github.com/orgs/SasView/discussions/2951)
    * Data Explorer data/plot/trend/perspective representations
    * Plotting refactor integration (port into refactor branch - ideally before the hackathon...)
    * HDF file loader interface (general loader for any HDF file)
    * MagSANS data handling
    * Slicer front-end
  * SasData:
    * Data loaders (ensure all are working)
    * Data Trends (finalize)
    * Linear Algebra operations
    * Slicing backend
    * Should https://github.com/SasView/sasdata/pull/47 be merged?
  * SasModels:
    * SasData integration (remove built-in data objects)

## Active branches
* SasData
  * Main refactoring branch: https://github.com/SasView/sasdata/tree/refactor_24
  * SasData refactor API: https://github.com/SasView/sasdata/tree/sasview-database
* SasView
  * Main refactoring branch: https://github.com/SasView/sasview/tree/refactor_24
  * HDF5 file viewer: https://github.com/SasView/sasview/tree/3011-hd5-file-viewer
  * Plotting refactor (proof of concept): https://github.com/SasView/sasview/tree/plotting_refactor_tabs
  * Plotting refactor (initial integration): https://github.com/SasView/sasview/tree/plotting_refactor_integration
  * Plotting refactor (integration rebased to refactor): https://github.com/SasView/sasview/tree/refactor_24_plotting_refactor_integration_rebase
  * Plotting refactor (subplots): https://github.com/SasView/sasview/tree/plotting_refactor_integration_add_plotwidget_as_subwindow
  * Plotting refactor (perspective plots): https://github.com/SasView/sasview/tree/plotting_refactor_integration_add_fixedTabs
  * Data Explorer: https://github.com/SasView/sasview/tree/refactor24-data-explorer
  * Fixes to data explorer: https://github.com/SasView/sasview/tree/refactor24-data-explorer-fixes

## Summary