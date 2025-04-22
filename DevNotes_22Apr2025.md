**General updates**
* Next contributor camp planning
  * Are there any updates?
* SasView technical meeting - Every Friday 9am EDT/2pm GMT/3pm CEST (Jeff)

**Status updates of ongoing projects**
* Database (Summer/Marie/Jeff) - Summer to demo
* Refactoring Project (James/Lucas/Adam/Jeff)
* Flatpak (James)
* Including the full ausaxs including hydration layer, excluded volume, etc ...? (Kristian/Jeff)
* Shape2SAS Integration (Thomas/Jeff)
* [Pore size distribution and 3 phase invariant](https://github.com/SasView/sasview/pull/3247)

**ADRs**
* [ADR for creating ADRs](https://github.com/orgs/SasView/discussions/3243)
* [Freezing dependency versions on release](https://github.com/orgs/SasView/discussions/3245)
  * Pins will be generated based on the latest versions of packages on the day of the code freeze
  * Pins are generated separately for each platform. macOS Intel, and ARM count as **separate platforms** for this purpose.
  * To avoid issues around Python versions, we will **only build for Python 3.11** for this release.

**6.1 release** (James)
* Schedule
  * Feature freeze - 30th April
    * Alpha release following this release?
  * Bug Fixes on New Features until End of May
    * Proposed code freeze date: 30th May. Last working day of May, and same day as the technical meeting.
  * Full Release - End of June. Release date TBD but should be set in mid-June.
* sasmodels and sasdata
  * There will be a new sasmodels 1.0.10 release to coincide with SasView 6.1.0
  * This release will follow the same schedule as 6.1.0, meaning code freeze dates will be the same.
  * The exception is the release date which will happen before SasView 6.1.0 is released.
  * Do we need a new sasdata release? There doesn't seem to be any recent activity on this repository (aside from the refactoring branch).
* PRs
  * https://github.com/SasView/sasview/pulls?q=is%3Aopen+is%3Apr+label%3A%22SasView+6.1.0%22
  * https://github.com/SasView/sasmodels/pulls?q=is%3Aopen+is%3Apr+label%3A%22SasModels+1.0.10%22


**PRs**
  * https://github.com/SasView/sasview/labels/Discuss%20At%20The%20Call
  * https://github.com/SasView/sasmodels/labels/Discuss%20At%20The%20Call
  * https://github.com/SasView/sasdata/labels/Discuss%20At%20The%20Call
  * Any others?

**Other business - As time permits**
* Questions from Help desk:
  * Anything new?
* Help Mailing List: We have volunteers into July (https://github.com/SasView/sasview/wiki/DevNotes_HelpDesk)
* Codescene pull request checks 

**AOB?**
