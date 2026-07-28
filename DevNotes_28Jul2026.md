## Presentation from Sujaya
* Discussion of work over the past year as ISIS Industrial Placement student

## General updates (roundtable)
* Any technical meeting updates
  * [Technical meeting notes - July 24](https://github.com/SasView/sasview/wiki/DevNotes_24Jul2026_Technical)
  * SasView 6.2.0rc1 released
  * Looking at issues and deciding whether to tackle now or leave for 6.2.1 bugfix release
  * Paul S. to release manage version 6.2.1
* Refactoring project updates
  * Looking at September for next refactoring project hackathon - likely 2nd or 3rd week of the month
* SASBDB integration project (Wojciech)
   * The context file for AI assisted coding moved out from the PR https://github.com/orgs/SasView/discussions/4069 
* [Generic Scattering Calculator](https://github.com/SasView/sasview/wiki/DevNotes_GSC_WG)
  * Updated latest mock-up 
* SasModels working group (refactoring project and marketplace vs core etc) (Paul)
* Contributor Camp XV - Prague
  * [Registration](https://workshops.ill.fr/event/586/registrations/395/) is now available!
    * Please register to indicate attendance numbers and indicate likely work packages
    * If you have posters, please bring them
  * [planning/info page](https://github.com/SasView/sasview/wiki/ContributorCampXV)
  * Need to turn working group discussions into concrete Contributor Camp tasks
* Update/Questions on Contributor Camp XVI at Soleil (Tentative late October/beginning of November, April is another option).
* Mailing list migration
  * Seems to have gone smoothly, please raise any issues you encounter
  * Addresses show up as "Paul Butler via [address]"

## 6.2.0 Release - Sujaya
Discussion on status
* [SasView 6.2.0rc1](https://github.com/SasView/sasview/releases/tag/v6.2.0rc1)
* Status of Release Candidate testing
  * Looks good so far
* Any new issues?
  * Minor issues with the What's New window and batch slicing have been addressed and will be included in the release
  * Issues with polydispersity will be addressed later.
* Updated timeline:
  * July 24th: release candidate is published
  * Final release: July 30th
 
## PRs
### [sasview](https://github.com/SasView/sasview/pulls): 
* v6.2.0 and recent release work
  * [#4046](https://github.com/SasView/sasview/pull/4046) Remove old cards in What's New
    * Consider parent widget here
* CI related
  * [#3842](https://github.com/SasView/sasview/pull/3842) Add pixi configuration
  * [#3932](https://github.com/SasView/sasview/pull/3932) Attach binaries to release page on tag
  * [#3947](https://github.com/SasView/sasview/pull/3947) Cancel concurrent nightly builds
  * [#3974](https://github.com/SasView/sasview/pull/3974) Allow pytest from base project directory - NEEDS FINAL FUNCTIONALITY REVIEW - butler
* Old bug fixes and feature upgrades
  * [#3995](https://github.com/SasView/sasview/pull/3995) Undo/redo stack for perspectives
  * [#3996](https://github.com/SasView/sasview/pull/3996) Fix invariant plot sliders -- Paul S. to approve
  * [#4054](https://github.com/SasView/sasview/pull/4054) Reorganises Shape2SAS UI for plots -- review in progress
  * [#4064](https://github.com/SasView/sasview/pull/4064) Fix call to setSlicer post API change
  * [#4067](https://github.com/SasView/sasview/pull/4067) fix the fit_started flag enablement
* SASBDB integration
  * [#3912](https://github.com/SasView/sasview/pull/3912) Export to SASBDB - DRAFT
  * [#3913](https://github.com/SasView/sasview/pull/3913) Load from SASBDB

### [sasmodels](https://github.com/SasView/sasmodels/pulls):
* [#608](https://github.com/SasView/sasmodels/pull/608) Better integration -- this seems rather long standing, consider with reference to adaptive integration
* [#719](https://github.com/SasView/sasmodels/pull/719) Aggregate and chain structure-factor models - active review
* [#722](https://github.com/SasView/sasmodels/pull/722) Fractal S(Q) accuracy at small Q
* [#737](https://github.com/SasView/sasmodels/pull/737) Remove warnings from non-pd kernels
* [#743](https://github.com/SasView/sasmodels/pull/743) Add peak_voigt model - NEW

### [sasdata](https://github.com/SasView/sasdata/pulls):
* [#213](https://github.com/SasView/sasdata/pull/213) SasData Database - needs conflict resolution - approved
* [#216](https://github.com/SasView/sasdata/pull/216) Trend Object Extended Work

## Help desk staffing
https://github.com/SasView/sasview/wiki/DevNotes_HelpDesk

* Check summer coverage - coverage falls in autumn

## AOB