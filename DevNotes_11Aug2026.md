## New Project Presentation
Integrating COSMiCS (https://lnkd.in/d4jRffRd) into SasView - Erik Lars Ivar H. MAX IV

## General updates (roundtable)

- Any technical meeting updates?
- Refactoring project updates?
- SASBDB integration project (Wojciech)
  - on hold till July
- [Generic Scattering Calculator](https://github.com/SasView/sasview/wiki/DevNotes_GSC_WG) redesign working group
  - the webpage has been updated
  - A 3rd meeting will be scheduled to try to finalize a concept.
  - Would be nice to be in a position to start working on implementation at contributor camp
- Sasmodels working group (refactoring project and marketplace vs core etc) (Paul)
  - Wiki pages generated https://github.com/SasView/sasview/wiki/DevNotes_ModelsWG
  - Kickoff meeting delayed until...
  - Would be nice to be in a position to start working on implementation at contributor camp
- Contributor Camp XV - Prague -- UPDATES?
  - [planning/info page](https://github.com/SasView/sasview/wiki/ContributorCampXV)
- Mailing lists.
  - Migrating to a new server in the next few weeks 
  - AND, in the process, upgrading from MM2 to MM3  
    - SHOULD be no change for mail recipients (except for few minutes glitch in receipts)
    - IF you manage your list account - you will need to create a new one using the email address you receive email on. 
    - Archives will be more easily searchable (and indexable?)
    - mail should handle modern security much better.

## 6.2.0 Release - Sujaya

Discussion on status
- status of testing
- status of reported 6.2 bugs
   - BLOCKERS: [#3976](https://github.com/SasView/sasview/issues/3976) and [#4018](https://github.com/SasView/sasview/issues/4018)
- Any issues
   - need to discuss [#4011](https://github.com/SasView/sasview/issues/4011)
- Are we ready for the final release? If not, what is needed?
   - [#4015](https://github.com/SasView/sasview/pull/4015) - needs reviewer
   - [#4008](https://github.com/SasView/sasview/pull/4008) - needs review
   - Bumps v1.0.5 released


> - Code freeze started on 15th May.
>   - [Release checklist](https://github.com/SasView/sasview/wiki/v6.2.0)
>   - New versions for SasModels (1.0.13) and SasData (0.12.1)
>     - Tag v0.12.0 inadvertently generated. Version associated with SasView v6.2.0 will be a point release.
>   - The latest betas available for testing:
>     - [SasView B1](https://github.com/SasView/sasview/releases/tag/v6.2.0b1)
>     - [SasModels B1](https://github.com/SasView/sasmodels/releases/tag/v1.1.0b1)
>     - [SasData B1](https://github.com/SasView/sasdata/releases/tag/v0.12.0b1)
>   - Enter issues as sub-issues of [#3955](https://github.com/SasView/sasview/issues/3955)
>     - Bumps DREAM plots issue to be fixed in bumps v1.0.5 (forthcoming)
>     - Release dependency lists not used to generate release (pins in requirements.txt?)

> - Timeline:
>   - Mid June: end of alpha testing, Beta1 release
>   - ~June 24-26: Final release candidate
>   - End of June/early July: full release

> - Rules:
>   - only bug fixes and documentation relevant to new features
>   - no new models


## Discussions
- Contributor Camp XVI - Paris
  - Need to submit the proposal by mid September
  - Biggest decision now = dates. Preferences and when do avoid (SAS2027 for example but how far separated?)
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