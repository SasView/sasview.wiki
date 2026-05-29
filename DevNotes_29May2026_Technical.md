**Next Refactor Hackathon**
* Refactor Hackathon II: June 3-5
* [Wiki Page](https://github.com/SasView/sasview/wiki/RefactorHackathon%E2%80%902026%E2%80%90II)
* Bad Dates for future Hackathons:
  * NOBUGS: Sept. 21-25
  * Contributor Camp: Nov. 3-9
  * ESS-ILL User Meeting: Nov. 18-20
* Work Pacakges:
  * SasView:
    * Undo stack planning and design (http://github.com/orgs/SasView/discussions/2951) - Piotr Rozycko
    * Data Explorer data/plot/trend/perspective representations
    * Plotting refactor integration - https://github.com/SasView/sasview/tree/refactor_24_plotting_refactor_integration_rebase
    * HDF file loader interface (general loader for any HDF file) - Paul Butler
    * ASCII file loader interface (fix and/or document issues found in testing) - Paul Butler - 2D DAT files still in question - https://github.com/SasView/sasview/issues/3533
    * MuMag data handling - The base work is in https://github.com/SasView/sasview/tree/refactor24-data-explorer
    * Slicer front-end
  * SasData:
    * Data loaders (ensure all are working and add as-needed)
    * Data Trends (finalize) - Miguel Gonzalez
    * Slicing backend - Jeff Krzywon
    * SasData refactor API: https://github.com/SasView/sasdata/tree/sasview-database - Jeff to finalize
  * SasModels:
    * SasData integration (remove built-in data objects)

**Pull Requests to Discuss**
* [SasView](https://github.com/SasView/sasview/pulls)
* [SasModels](https://github.com/SasView/sasmodels/pulls)
* [SasData](https://github.com/SasView/sasdata/pulls)

**[6.2.0](https://github.com/SasView/sasview/wiki/v6.2.0)**
* Code freeze: Alpha 2 is out. Alpha 3 pending
* Outstanding PRs and Issues:
* Related to an ADR discussion, but what can come after the code freeze?
  * No
    * Bug fixes for features not introduced in v6.2.0
    * Models in sasmodels
    * Documentation not for new features
  * Within reason
    * Bug fixes for features added between v6.1.3 and v6.2.0
    * Documentation on new features
  * Always a yes
    * Release notes
    * Build/CI issues

**Status updates of ongoing projects**
* CodeScene and Ruff (Paul S./Jeff)
  * CodeScene integration - [`Minimal Safety Net` complete](https://github.com/SasView/sasview/wiki/DevNotes_DevGuide_CodeSceneIntegration)
    * [Enabling on sasdata](https://github.com/SasView/sasdata/pull/202) - **Wait until after 6.2.0 release**
    * Merge the PR before Sept. Hackathon to allow developers to test prior to Nov. Contributor Camp

**ADRs**
* To finalize:
  * https://github.com/orgs/SasView/discussions/3171#discussioncomment-15497631: Linter - to be proposed at next biweekly meeting
  * https://github.com/orgs/SasView/discussions/3475: Release automation - To be proposed at next biweekly meeting
    * Final write-up: https://github.com/orgs/SasView/discussions/3475#discussioncomment-16757778
    * Zenodo generation: `build_tools/release_automation.py` - Piotr to look into Zenodo DOI generation that he knows of in other repos
    * Pypi publishing: Work started in sasdata. Finalize and port to sasview and sasmodels - Piotr to work on - https://github.com/SasView/sasdata/blob/master/.github/workflows/test.yml#L84
    * Upload binaries to releases: Already working for nightly build. Port in progress - [Draft PR](https://github.com/SasView/sasview/pull/3932)
* Ongoing discussions:
  * https://github.com/orgs/SasView/discussions/3934: Defining the release process and release manager
    * Some of the process is outlined in https://github.com/SasView/sasview/wiki/DevNotes_DevGuide_ReleaseChecklistTemplate
    * Release notes for Dev releases? Cumulative from previous stable release or from last dev release? Final release should have cumulative.
    * Delete/pare-down/hide dev releases after stable release? As long as we keep the tags and the binaries, the release notes can be pared down. More work for release manager if pared down. Likely keep as is to not create more work for ourselves.
  * No Link: Contributing to SasView: Define the process, i.e. what the requestor needs to provide, level of support from the existing community, and what that gets the contributor
    * Convert https://github.com/SasView/sasview/wiki/contribution_acknowledgments to an ADR - Paul B. to convert prior to the Nov. Contributor Camp


**AOB?**