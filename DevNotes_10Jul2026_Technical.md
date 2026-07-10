**New Topics to Discuss**

**General**
* Introduce Erik Hedin, new MAXIV student.

**Version [6.2.0](https://github.com/SasView/sasview/wiki/v6.2.0)**
* [Beta 2](https://github.com/SasView/sasview/releases/tag/v6.2.0b2) is out
* This beta addresses the critical issues with the "Freeze Datasets" button on plots (and freezing datasets more widely), and the Mac documentation issue.
  * Further feedback from Mac users will be appreciated.
  * Wojtek has found the new installer works as expected.
* Outstanding Issues:
  * See the [top-level issue](https://github.com/SasView/sasview/issues/3955)
  * Do any of these need to be addressed before release?
    * Licence update issue [#4036](https://github.com/SasView/sasview/issues/4036) to be discussed at the fortnightly meeting on 14th July
    * Feedback from testers on problems with the truncated octahedron model problem [#3993](https://github.com/SasView/sasview/issues/3993) would be welcome. It is likely that those installing into a new environment will be ok, but updating a recent dev version may encounter problems.
* Any further issues/additions to the list?

**Status updates of ongoing projects**
* CodeScene and Ruff (Paul S./Jeff)
  * CodeScene integration - [`Minimal Safety Net` complete](https://github.com/SasView/sasview/wiki/DevNotes_DevGuide_CodeSceneIntegration)
    * Now [merged](https://github.com/SasView/sasdata/pull/202) into SasData - feedback welcome.

**ADRs**
* To finalize - Paul Sharp sent both out to the developers list for review:
  * https://github.com/orgs/SasView/discussions/3171#discussioncomment-17148772: Linter - to be proposed at next biweekly meeting
  * https://github.com/orgs/SasView/discussions/3475: Release automation - To be proposed at next biweekly meeting
    * Final write-up: https://github.com/orgs/SasView/discussions/3475#discussioncomment-16757778
    * Zenodo generation: `build_tools/release_automation.py` - Piotr to look into Zenodo DOI generation that he knows of in other repos
    * Pypi publishing: Work started in sasdata. Finalize and port to sasview and sasmodels - Piotr to work on - https://github.com/SasView/sasdata/blob/master/.github/workflows/test.yml#L84
    * Upload binaries to releases: Already working for nightly build. Port in progress - [Draft PR](https://github.com/SasView/sasview/pull/3932)
   * Minor comments to address for linter ADR, nothing received for release automation.
   * Should be able to finalise these at the next fortnightly meeting.
* Ongoing discussions:
  * https://github.com/orgs/SasView/discussions/3934: Defining the release process and release manager
    * Some of the process is outlined in https://github.com/SasView/sasview/wiki/DevNotes_DevGuide_ReleaseChecklistTemplate
    * Release notes for Dev releases? Cumulative from previous stable release or from last dev release? Final release should have cumulative.
    * Delete/pare-down/hide dev releases after stable release? As long as we keep the tags and the binaries, the release notes can be pared down. More work for release manager if pared down. Likely keep as is to not create more work for ourselves.
  * No Link: Contributing to SasView: Define the process, i.e. what the requestor needs to provide, level of support from the existing community, and what that gets the contributor
    * https://github.com/SasView/sasview/wiki/contribution_acknowledgments to an ADR - Paul B. to convert prior to the Nov. Contributor Camp

**AOB?**

* Pull request to merge 6.2.0 release branch into main [#4047](https://github.com/SasView/sasview/pull/4047) requires review.