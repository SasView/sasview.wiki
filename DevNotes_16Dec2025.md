**General Updates**
* ESS/ILL User meeting (late 2026, dates TBD): Desire to host a SasView tutorial as a satellite. US contributors unlikely to participate in person.
* Wojtek setting up a working group to redesign the generic scattering calculator

**6.1.2 Release**
* 6.1.2 RC1 is available for testing: https://github.com/SasView/sasview/releases/tag/v6.1.2rc1
* The release branch included other work (see release notes)
* Major fixes included:
  * Plugin models
  * Two-Yukawa (new [sasmodels v1.0.12](https://github.com/SasView/sasmodels/releases/tag/v1.0.12) release available)
* Other features included:
  * Removal of run.py
  * Use pyAUSAXS package instead of AUSAXS library
  * Build issues:
    * No MacOS build for Intel architecture
    * Windows build generated on tag is unsigned (suggesting https://github.com/SasView/sasview/pull/3617 may be too aggressive)
* Issues noted during testing: https://github.com/SasView/sasview/issues/3793
* 6.1.3 release for early next year (Feb/Mar) to fix other issues noted?

**Open Pull Requests**

* SasView - 16 ready for review, 9 in draft

  * [#3754](https://github.com/SasView/sasview/pull/3754) - Show the correlation stats as a table - Piotr to merge?
  * [#3776](https://github.com/SasView/sasview/pull/3776) - Fitting widget refactor part3 - Issues noted during review 
  * [#3786](https://github.com/SasView/sasview/pull/3786) - Support for SAXS fitting - Needs reviewers
  * [#3790](https://github.com/SasView/sasview/pull/3790) - Slider widget for parameters - Needs reviewers
  * [#3544](https://github.com/SasView/sasview/pull/3544) - shape2sas plugin models - Approved - ready to merge?

* SasData - 1 ready for review, 5 drafts, 1 in question

  * [#178](https://github.com/SasView/sasdata/pull/178) - Adding ND rebinner to refactor_24 - Merge conflicts introduced by merge commit
  * [#47](https://github.com/SasView/sasdata/pull/47) - manipulations.py rewrite - Keep open?

* SasModels - 11 ready for review, 2 competing (#608 and #658), 3 drafts

  * [#687](https://github.com/SasView/sasmodels/pull/687) - Adding truncated octahedron model (python and c) - Approved - Merge?
  * [#689](https://github.com/SasView/sasmodels/pull/689) - Model for a mixture of two homopolymers (case 0 in rpa model) - Outstanding questions
  * [#667](https://github.com/SasView/sasmodels/pull/667) - Guinier-Porod model limits - Approved - merge?
  * [#673](https://github.com/SasView/sasmodels/pull/673) - Fix limits on angles and angular dispersity - Review by Dirk requested
  * [#667](https://github.com/SasView/sasmodels/pull/677) - Repeated error in OpenCL - Needs reviewer

**Refactoring Project**
* The refactoring roadmap is available [here](https://github.com/SasView/sasdata/blob/refactor_24/sasdata/refactor_roadmap.rst)
* Friday technical meeting overview <add summary here after the meeting>

**CodeScene and Ruff**
* Ruff is setup on SasView, SasData and SasModels.
* Codescene is enabled for SasData using in-repo config files (https://github.com/SasView/sasdata/tree/master/.codescene). The config is very loose and may not trigger for much.
  * Decision:
    * Need to tweak config to ensure the code is checked, but isn't onerous to developers
    * Look at other projects that use CodeScene and how they use it
    * Need writeup on issues noted by CodeScene: what they mean, why they are an issue, what can trigger the issue, and ways to fix the issue
    * Once sasdata CodeScene is in a helpful state, move config files to both sasmodels and sasview

**ADRs**
  * Sent to the mailing list - any new discussion?
    * https://github.com/orgs/SasView/discussions/3245: Dependency Freezing
      * Jeff to write final version
      * Include info on freezing between versions (no changes between bug fixes, small changes for feature revisions, and open for major changes, unless issues found with specific dependency versions), and remove pins when merging release branch into main
    * https://github.com/orgs/SasView/discussions/3170: Type hints
      * Finalize?
    * https://github.com/orgs/SasView/discussions/3583: Revised ADR Process
      * Finalize?
  * Ongoing discussion:
    * https://github.com/orgs/SasView/discussions/3171: Linter
      * Send out for review? Paul Sharp?
    * https://github.com/orgs/SasView/discussions/3511: Use web browser instead of built-in window
    * https://github.com/orgs/SasView/discussions/3503: Citing SasView and Parallel Projects

**Help Desk Staffing needs**
* Steve is primary and Miguel is secondary for December.
* We have holes in the schedule from January onwards. Anybody willing and able?

**AOB?**
