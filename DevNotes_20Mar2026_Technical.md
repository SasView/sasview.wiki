**Refactor Hackathon Summary**
* Refactor Hackathon
  * Packages Worked On:
    * SasView:
      * Undo stack - Piotr
    * SasData:
      * Data loaders verification and testing - Paul B
      * Data Trends - Miguel
      * Linear Algebra operations - Paul S.
      * Slicing backend - Jeff

**Contributor Camp**
* Nov 3-9, 2026, in Prague
* https://github.com/SasView/sasview/wiki/ContributorCampXV

**6.2.0**
* Time to start planning and creating a timeline
* Currently June/July planned release date (following most recent cadence - feature release once per year, with 1-3 bug fix releases in between)
* Using 6.1.0 as an example - https://github.com/SasView/sasview/wiki/DevNotes_25Feb2025:
  * Schedule:
    * Feature freeze - End of April with alpha release immediately following
    * Bug Fixes on New Features - until End of May (a couple after) - RC1 immediately followed
    * Full Release planned - End of June
    * Actual release date - July 3
  * What branch to originate from?
    * main
    * Create release branch at the time of code freeze
    * Pull requests for fixes should be based off the release branch
  * What is already in main?
  * What other features are desired?
  * What features should be highlighted in the what's new panel?

**Status updates of ongoing projects**
* SAXS fitting (Kristian): [Ready to merge?](https://github.com/SasView/sasview/pull/3786) A second review would be helpful.
* CodeScene and Ruff (Paul S./Jeff)
  * Linting work complete - ADR write-up available
  * CodeScene integration - [Wiki In Progress](https://github.com/SasView/sasview/wiki/DevNotes_DevGuide_CodeSceneIntegration)
    * Jeff to finish off write up for `Minimal Safety Net`
    * What thresholds should we use for different things?: https://github.com/SasView/sasdata/blob/master/.codescene/code-health-rules.json
    * Once write up is finished and thresholds are decided, enable on sasdata
    * Add write up on `Quality Guardians`
    * https://codescene.io/docs/guides/pr-integration/integrate-into-ci-cd.html
* SasPubs
  * CI running again!: Moved to https://github.com/SasView/sasview.github.io to allow GitHub Actions bot to push to repo.
  * Pub list available on Zenodo: https://www.zotero.org/groups/2309096/sasview
  * Need people to find publications

**Pull Requests**
* [SasView](https://github.com/SasView/sasview/pulls)
  * Use browser for help: https://github.com/SasView/sasview/pull/3847
  * Fit Report enhancements: https://github.com/SasView/sasview/pull/3870
  * Duplicated CI: https://github.com/SasView/sasview/pull/3866
* [SasModels](https://github.com/SasView/sasmodels/pulls)
* [SasData](https://github.com/SasView/sasdata/pulls)
  * Unrecognized units: https://github.com/SasView/sasdata/pull/190

**ADRs**
* To finalize:
  * https://github.com/orgs/SasView/discussions/3171#discussioncomment-15497631: Linter
* Ongoing discussion:
  * https://github.com/orgs/SasView/discussions/3511: Use web browser instead of built-in window - Who can write the final suggestion?
* New to discuss
  * No link: Defining the release process and release manager - Jeff to create discussion
  * No Link: Contributing to SasView: Define the process, i.e. what the requestor needs to provide, level of support from the existing community, and 
  * https://github.com/orgs/SasView/discussions/3475: Release automation (can we assign some tasks...?)
    * Create suggestion to discuss at Tuesday meeting?
    * Zenodo generation - `build_tools/release_automation.py`, but would need tweaks, the ability to commit changes, and the ability to change release tags
    * Pypi publishing - Work started in sasdata
    * Upload binaries to releases - Already working for nightly build

**AOB?**