## General updates (roundtable)
- Any technical meeting updates?(Krzywon/Sharp)
- Refactoring project updates? (Sharp)
- SASBDB integration project (Wojciech)
- [Generic Scattering Calculator](https://github.com/SasView/sasview/wiki/DevNotes_GSC_WG) redesign working group (Wojciech)
  - the webpage has been updated
  - A 3rd meeting will be scheduled to try to finalize a concept.
  - Would be nice to be in a position to start working on implementation at contributor camp
- Sasmodels working group (refactoring project and marketplace vs core etc) (Butler)
  - Wiki pages generated https://github.com/SasView/sasview/wiki/DevNotes_ModelsWG
  - Kickoff meeting delayed until...
  - Would be nice to be in a position to start working on implementation at contributor camp
- Contributor Camps (Butler)
  - camp XV - Prague [planning/info page](https://github.com/SasView/sasview/wiki/ContributorCampXV)
  - camp XVI - Soleil submitted

## New Project Presentation
Integrating COSMiCS (https://lnkd.in/d4jRffRd) into SasView - Erik Lars Ivar H. MAX IV

## Releases 
- 6.2.0 Release is out
- 6.2.1 Discussion
  - Urgency/timeline?
    - release prior to contributor camp?
    - Urgency depends on severity of bugs being fixed?
  - Content?

## Discussions
- SAS2027
  - Should we schedule a community meeting (as in Traverse City - SAS2018)?
  - Should we think about training sessions of some kind?
- ADRs sent out for review
  - [New code should be formatted using a linter](https://github.com/orgs/SasView/discussions/3171) -- sent out on June 12

## PRs 
### [sasview](https://github.com/SasView/sasview/pulls): 33 open, 14 in draft
  - Potentially for v6.2.0
    - [#4015](https://github.com/SasView/sasview/pull/4015) FIXES 6.2 reported error #4013 "Credits throw error"
    - [#4014](https://github.com/SasView/sasview/pull/4014) FIXES #4003 throwing too many plots into explorer -- is this a 6.2 bug?
    - [#4008](https://github.com/SasView/sasview/pull/4008) FIXES #4000 matplotlib error -- seems like a 6.2 bug?
      - [#4000](https://github.com/SasView/sasview/pull/4000) HIDES #4000 but not a fix .. but approved
    - [#4006](https://github.com/SasView/sasview/pull/4006) FIXES #4003 part 2 see above about 6.2 bug issue?
    - [#3967](https://github.com/SasView/sasview/pull/3967) Report backgrounds - APPROVED 
    - [#3975](https://github.com/SasView/sasview/pull/3975) Multiline log messages - APPROVED ... is it 6.2?
  - CI related
    - [#3842](https://github.com/SasView/sasview/pull/3842) Add pixi configuration
    - [#3932](https://github.com/SasView/sasview/pull/3932) Attach binaries to release page on tag
    - [#3947](https://github.com/SasView/sasview/pull/3947) Cancel concurrent nightly builds
    - [#3974](https://github.com/SasView/sasview/pull/3974) Allow pytest from base project directory - NEEDS FIAL FUNCTIONALITY REVIEW - butler
  - Old bug fixes and feature upgrades
    - [#3910](https://github.com/SasView/sasview/pull/3910) Safe flag- APPROVED
    - [#3962](https://github.com/SasView/sasview/pull/3962) Size Distribution calculator clean up - APPROVED
    - [#3963](https://github.com/SasView/sasview/pull/3963) Single kernel call for volume and intensity - approved but failing
    - [#3965](https://github.com/SasView/sasview/pull/3965) Adds PDF report for Size Distribution
    - [#3995](https://github.com/SasView/sasview/pull/3995) Undo/redo stack for perspectives
    - [#3996](https://github.com/SasView/sasview/pull/3996) Fix invariant plot sliders
    - [#4009](https://github.com/SasView/sasview/pull/4009) Size Distribution trust bar

### [sasmodels](https://github.com/SasView/sasmodels/pulls): 11 open, 6 in draft
  - [#704](https://github.com/SasView/sasmodels/pull/704) Torus with elliptical shell model - APPROVED
  - [#705](https://github.com/SasView/sasmodels/pull/705) Tetrapod model - APPROVED
  - [#722](https://github.com/SasView/sasmodels/pull/722) Fractal S(Q) accuracy at small Q
  - [#730](https://github.com/SasView/sasmodels/pull/730) Check adaptive example documentation - Possibly for sasmodels 1.1.0 final - READY??
  - [#737](https://github.com/SasView/sasmodels/pull/737) Remove warnings from non-pd kernels

### [sasdata](https://github.com/SasView/sasdata/pulls): 8 open, 3 in draft

- [#207](https://github.com/SasView/sasdata/pull/217) Averaging and manipulations refactor - APPROVED?
- [#213](https://github.com/SasView/sasdata/pull/213) SasData Database - needs conflict resolution and reviewers
- [#216](https://github.com/SasView/sasdata/pull/216) Trend Object Extended Work
- [#219](https://github.com/SasView/sasdata/pull/219) Remove Absolute Temperature


## Help desk staffing
[https://github.com/SasView/sasview/wiki/DevNotes_HelpDesk](https://github.com/SasView/sasview/wiki/DevNotes_HelpDesk)

## AOB