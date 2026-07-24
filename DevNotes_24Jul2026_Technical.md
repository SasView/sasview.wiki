**New Topics to Discuss**
* Sujaya's last technical meeting
  * Help to review his PRs
* James is returning
* Next Hackathon
  * Prior to Contributor Camp (September?)
  * Any dates we should avoid?
    * NOBUGS: Sept. 21-25
    * Delaware Neutron Day: Sept. 24-25
* Planning for Contributor Camp
  * Who is planning to attend? Register!
  * Discussion on presentations, projects, and collaborations

**Version [6.2.0](https://github.com/SasView/sasview/wiki/v6.2.0)**
* [Release Candidate 1](https://github.com/SasView/sasview/releases/tag/v6.2.0rc1) is out
* Outstanding Issues:
  * See the [top-level issue](https://github.com/SasView/sasview/issues/3955)
    * Truncated octahedron model problem [#3993](https://github.com/SasView/sasview/issues/3993) - What was the discussion last time?
  * PRs:
    * [SasModels #730](https://github.com/SasView/sasmodels/pull/730): Documentation for adaptive integration example file - Include in final release?
* Release manager for 6.2.x bug fix releases?
* Any further issues/additions to the list?

**Status updates of ongoing projects**
* CodeScene and Ruff (Paul S./Jeff)
  * CodeScene integration: Post-6.2.0 release - enable on sasmodels and sasview?

**Outstanding PRs**
* SasView
  * Ready to merge?
    * PDF Reports for Size Distribution: [#3965](https://github.com/SasView/sasview/pull/3965)
    * Pytest from the base directory: [#3974](https://github.com/SasView/sasview/pull/3974)
    * Multiline logging: [#3975](https://github.com/SasView/sasview/pull/3975)
  * Needs reviewers
    * Shape2SAS reorg: [#4054](https://github.com/SasView/sasview/pull/4054)
    * Old cards in What's New: [#4046](https://github.com/SasView/sasview/pull/4046)
* SasModels
  * Ready to merge?
    * Torus elliptical shell model: [#704](https://github.com/SasView/sasmodels/pull/704)
    * Unused step warning: [#737](https://github.com/SasView/sasmodels/pull/737)
* SasData
  * Refactor Trend: [#216](https://github.com/SasView/sasdata/pull/216)
  * Database: [#213](https://github.com/SasView/sasdata/pull/213)
* SasView.github.io
  * Update Acknowledgement Section on Website: [#37](https://github.com/SasView/sasview.github.io/pull/37)

**ADRs**
* Finalized
  * https://github.com/orgs/SasView/discussions/4055: Linter
* To Finalize
  * https://github.com/orgs/SasView/discussions/3475: Release automation
    * Final write-up: https://github.com/orgs/SasView/discussions/3475#discussioncomment-16757778
    * Zenodo generation: `build_tools/release_automation.py` - Piotr to look into Zenodo DOI generation that he knows of in other repos
    * Pypi publishing: Work started in sasdata. Finalize and port to sasview and sasmodels - Piotr to work on https://github.com/SasView/sasdata/blob/master/.github/workflows/test.yml#L84
    * Upload binaries to releases: Already working for nightly build. Port in progress - [Draft PR](https://github.com/SasView/sasview/pull/3932)
  * Minor comments to address for linter ADR, nothing received for release automation.
  * Make final?
* Ongoing discussions:
  * https://github.com/orgs/SasView/discussions/3934: Defining the release process and release manager
    * Some of the process is outlined in https://github.com/SasView/sasview/wiki/DevNotes_DevGuide_ReleaseChecklistTemplate
    * Release notes for Dev releases? Cumulative from previous stable release or from last dev release? Final release should have cumulative.
    * Delete/pare-down/hide dev releases after stable release? As long as we keep the tags and the binaries, the release notes can be pared down. More work for release manager if pared down. Likely keep as is to not create more work for ourselves.
  * No Link: Contributing to SasView: Define the process, i.e. what the requestor needs to provide, level of support from the existing community, and what that gets the contributor
    * https://github.com/SasView/sasview/wiki/contribution_acknowledgments to an ADR - Paul B. to convert prior to the Nov. Contributor Camp

**AOB?**

