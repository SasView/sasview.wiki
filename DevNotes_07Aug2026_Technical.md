**New Topics to Discuss**
* Next Hackathon
  * https://github.com/SasView/sasview/wiki/RefactorHackathon%E2%80%902026%E2%80%90III
  * Planning for September
  * Answer the poll: JEFF TO MAKE NEW POLL
* Planning for Contributor Camp
  * Register!
  * Discussion on presentations, projects, and collaborations
    * What will be taught and what will be worked on depends on who attends!
    * Front-end presentations to orient people
    * Expected Projects
       * GSC based on discussions
       * Refactoring Project
       * Sasmodels refactor/rework
       * Magnetic SANS(?)
       * MCR-ALS project
       * Automating Releases

**Next bug fix release**
* [6.2.0](https://github.com/SasView/sasview/releases/tag/v6.2.0) is officially released!
  * Flatpak Release?
* Release manager for 6.2.x bug fix: Paul S.
* Timeline discussion

**Status updates of ongoing projects**
* CodeScene (Paul S./Jeff)
  * CodeScene integration: Post-6.2.0 release
    * JEFF TO MAKE PRs FOR SASVIEW AND SASMODELS
* MCR-ALS Project
* SasModels Refactor
* SASBDB Project:
  * One PR ready for review - ADD LINK
  * AI agent context file included: Discussion created (LINK NEEDED)
* James(?)

**Outstanding PRs**

NEED TO UPDATE THIS SECTION

* SasView
  * Ready to merge?
    * PDF Reports for Size Distribution: [#3965](https://github.com/SasView/sasview/pull/3965) - to merge
    * Pytest from the base directory: [#3974](https://github.com/SasView/sasview/pull/3974) - to merge
    * Multiline logging: [#3975](https://github.com/SasView/sasview/pull/3975)- 
  * Needs reviewers
    * Shape2SAS reorg: [#4054](https://github.com/SasView/sasview/pull/4054)
    * Old cards in What's New: [#4046](https://github.com/SasView/sasview/pull/4046) - likely have to wait
* SasModels
  * Ready to merge?
    * Torus elliptical shell model: [#704](https://github.com/SasView/sasmodels/pull/704) - to merge
    * Unused step warning: [#737](https://github.com/SasView/sasmodels/pull/737) - to merge
* SasData
  * Refactor Trend: [#216](https://github.com/SasView/sasdata/pull/216)
  * Database: [#213](https://github.com/SasView/sasdata/pull/213) - Jeff K. to resolve merge issues, Paul S. to review, and Jeff K. to merge
* SasView.github.io
  * Update Acknowledgement Section on Website: [#37](https://github.com/SasView/sasview.github.io/pull/37)
* Saspubs


**ADRs and other Discussion**
* To Finalize
  * https://github.com/orgs/SasView/discussions/3475: Release automation - Remove from ADRs and create issues for each step - Assignee is Jeff
    * Final write-up: https://github.com/orgs/SasView/discussions/3475#discussioncomment-16757778
    * Zenodo generation: `build_tools/release_automation.py` - Piotr to look into Zenodo DOI generation that he knows of in other repos
    * Pypi publishing: Work started in sasdata. Finalize and port to sasview and sasmodels - Piotr to work on https://github.com/SasView/sasdata/blob/master/.github/workflows/test.yml#L84
    * Upload binaries to releases: Already working for nightly build. Port in progress - [Draft PR](https://github.com/SasView/sasview/pull/3932)
* Ongoing discussions:
  * https://github.com/orgs/SasView/discussions/3934: Defining the release process and release manager
    * Some of the process is outlined in https://github.com/SasView/sasview/wiki/DevNotes_DevGuide_ReleaseChecklistTemplate
    * Release notes for Dev releases? Cumulative from previous stable release or from last dev release? Final release should have cumulative.
    * Delete/pare-down/hide dev releases after stable release? As long as we keep the tags and the binaries, the release notes can be pared down. More work for release manager if pared down. Likely keep as is to not create more work for ourselves.
  * No Link: Contributing to SasView: Define the process, i.e. what the requestor needs to provide, level of support from the existing community, and what that gets the contributor
    * https://github.com/SasView/sasview/wiki/contribution_acknowledgments to an ADR - Paul B. to convert prior to the Nov. Contributor Camp

**AOB?**
