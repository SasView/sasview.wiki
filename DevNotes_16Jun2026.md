## General updates (roundtable)

- Technical meeting updates - (Krzywon)
  - Technical meetings occur fortnightly on Fridays in alternate weeks from this meeting
    - June 26 - Skip? Many people out of town/on holiday
  - [Last Friday overview](https://github.com/SasView/sasview/wiki/DevNotes_12Jun2026_Technical):
    - Branch maintenance in the context of Rebase vs. Merge
    - Changed rulesets for branches named `release*` to allow modification to `release_6.2.0_fix_for_bug_x`

- Refactoring project updates
  - [Refactoring Hackathon II](https://github.com/SasView/sasview/wiki/RefactorHackathon%E2%80%902026%E2%80%90II) took place 3-5 June
  - Good progress on Trends, Slicers, and Undo Stack!

- SASBDB integration project (Wojciech)
  - on hold till July. Any further updates?

- [Generic Scattering Calculator](https://github.com/SasView/sasview/wiki/DevNotes_GSC_WG) redesign working group
  - the webpage has been updated
  - A 3rd meeting will be scheduled to try to finalize a concept.
  - Would be nice to be in a position to start working on implementation at contributor camp

- Sasmodels working group (refactoring project and marketplace vs core etc) (Paul and Wojciech)
  - Wiki pages generated https://github.com/SasView/sasview/wiki/DevNotes_ModelsWG
  - Kickoff meeting delayed until...
  - Would be nice to be in a position to start working on implementation at contributor camp

- Contributor Camp XV - Prague -- UPDATES?
  - [planning/info page](https://github.com/SasView/sasview/wiki/ContributorCampXV)
  - Registration page?
  - Hotel options - Finalized?
     - First hotel option: [Hermitage](https://www.hermitageprague.com/)
       - nearby (10 min walk)
       - closer to restaurants
     - considering another hotel option: [Grand Hotel](https://hoteltowers.cz/)
       - cheaper
       - arguably better amenities
       - decent place
       - bit further away (20 min walk)
       - metro station nearby


## 6.2.0 Release - Sujaya

- Code freeze started on 15th May.
  - [Release checklist](https://github.com/SasView/sasview/wiki/v6.2.0)
  - New versions for SasModels (1.0.13) and SasData (0.12.1)
    - Tag v0.12.0 inadvertently generated. Version associated with SasView v6.2.0 will be a point release.
  - The latest betas available for testing:
    - [SasView B1](https://github.com/SasView/sasview/releases/tag/v6.2.0b1)
    - [SasModels B1](https://github.com/SasView/sasmodels/releases/tag/v1.1.0b1)
    - [SasData B1](https://github.com/SasView/sasdata/releases/tag/v0.12.0b1)
  - Enter issues as sub-issues of [#3955](https://github.com/SasView/sasview/issues/3955)
    - Bumps DREAM plots issue to be fixed in bumps v1.0.5 (forthcoming)
    - Release dependency lists not used to generate release (pins in requirements.txt?)

- Timeline:
  - Mid June: end of alpha testing, Beta1 release
  - ~June 24-26: Final release candidate
  - End of June: full release

- Rules:
  - only bug fixes and documentation relevant to new features
  - no new models

## PRs - Goal today: Assign Reviewers
### [sasview](https://github.com/SasView/sasview/pulls): 27 open, 14 in draft
  - Potentially for v6.2.0
    - [#3967](https://github.com/SasView/sasview/pull/3967) Report backgrounds
    - [#3975](https://github.com/SasView/sasview/pull/3975) Multiline log messages
    - [#3977](https://github.com/SasView/sasview/pull/3977) Bumps pin
    - [#3999](https://github.com/SasView/sasview/pull/3999) Send to Data Explorer Documentation
  - CI related
    - [#3842](https://github.com/SasView/sasview/pull/3842) Add pixi configuration
    - [#3932](https://github.com/SasView/sasview/pull/3932) Attach binaries to release page on tag
    - [#3947](https://github.com/SasView/sasview/pull/3947) Cancel concurrent nightly builds
    - [#3974](https://github.com/SasView/sasview/pull/3974) Allow pytest from base project directory
  - New features
    - [#3962](https://github.com/SasView/sasview/pull/3962) Size Distribution calculator clean up
    - [#3963](https://github.com/SasView/sasview/pull/3963) Single kernel call for volume and intensity
    - [#3965](https://github.com/SasView/sasview/pull/3965) Adds PDF report for Size Distribution
    - [#3995](https://github.com/SasView/sasview/pull/3995) Undo/redo stack for perspectives
    - [#3996](https://github.com/SasView/sasview/pull/3996) Fix invariant plot sliders
    - [#3997](https://github.com/SasView/sasview/pull/3997) AUSAXS rigid body refinement

### [sasdata](https://github.com/SasView/sasdata/pulls): 10 open, 7 in draft

- [#207](https://github.com/SasView/sasdata/pull/207) Refactor averging.py and manipulations.py to use refactor Quantities
- [#213](https://github.com/SasView/sasdata/pull/213) SasData Database
- [#216](https://github.com/SasView/sasdata/pull/216) Trend Object Extended Work
Potentially close the following:
- [#62](https://github.com/SasView/sasdata/pull/62) Data Operation Interpolations: Superseded by refactor work
- [#106](https://github.com/SasView/sasdata/pull/106) SasData Database: Superseded by #213
- [#197](https://github.com/SasView/sasdata/pull/197) Refactor slicers: Potentially superseded by #207

### [sasmodels](https://github.com/SasView/sasmodels/pulls): 11 open, 6 in draft
  - [#722](https://github.com/SasView/sasmodels/pull/722) Fractal S(Q) accuracy at small Q
  - [#730](https://github.com/SasView/sasmodels/pull/730) Check adaptive example documentation - Possibly for sasmodels 1.1.0 final
  - [#737](https://github.com/SasView/sasmodels/pull/737) Remove warnings from non-pd kernels
  - Four models in the works - any updates?

### [sasview.github.io](https://github.com/SasView/sasview.github.io/pulls): 3 open
  - [#36](https://github.com/SasView/sasview.github.io/pull/36) Auto-update contributors list on website
  - [#37](https://github.com/SasView/sasview.github.io/pull/37) Consistent Acknowledgement on Website (Part 2)


## Acknowledgements
Will turn these ideas into an ADR for further discussion and eventual adoption - Paul Butler 

> > - How should we acknowledge contributing institutions? Do we continue to use logos? If so how do we decide?
> > - The suggestion we currently have is:
> >   - We will remove the logos from the SasView application and rephrase the wording to avoid listing institutions.
> >   - We will add lists of affiliations to the [people](https://www.sasview.org/people/) page on sasview.org, alongside a separate list of contributor camp hosts.
> >   - We will also update the grants section of the people page, and the [contributors.tsv](https://github.com/SasView/sasview/blob/main/build_tools/contributors.tsv) file in the SasView repo.
> > - We currently have around 30 contributing institutions, over 20 of which are universities.
> > - General consensus is that having full lists of institutions and/or logos on sasview.org is easier than in the application itself.
> > - Please let us know of any grants that we may be missing.

## ADRs sent out for review
- [New code should be formatted using a linter](https://github.com/orgs/SasView/discussions/3171)
- [Automating Release Processes](https://github.com/orgs/SasView/discussions/3475)

## Help desk staffing
[https://github.com/SasView/sasview/wiki/DevNotes_HelpDesk](https://github.com/SasView/sasview/wiki/DevNotes_HelpDesk)
- Covered into October (thanks Marianne!)

## AOB