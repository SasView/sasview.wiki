## General updates (roundtable)
- [Refactoring Project Hackathon IV](https://github.com/SasView/sasview/wiki/RefactorHackathon%E2%80%902026%E2%80%90IV) set for Dec. 7-9
- Any SASBDB integration project updates? (Wojciech)
- [Generic Scattering Calculator](https://github.com/SasView/sasview/wiki/DevNotes_GSC_WG) redesign working group (Wojciech)
  - Targeting a focused hackathon in 2027

***

***

## [Contributor Camp XV](https://github.com/SasView/sasview/wiki/ContributorCampXV) Prague, 3–9 Nov 2026 (Butler)
  - Progress Made: https://www.sasview.org/event-dashboard/?event=contributor-camp-xv
    - Many PRs still need reviewing (more below)
  - Work Organization: Two major working groups plus other ad hoc items (individual projects, release automation,bug/maintenance fixes, etc.)
    - Work accomplished:
      - infrastructure refactor and Diffraction perspective
        - **TODO** List all work done here
      - sasmodels rework (refactoring / marketplace vs core) [Wiki page](https://github.com/SasView/sasview/wiki/DevNotes_ModelsWG)
        - **TODO** List all work done here
      - other
        - **TODO** List all work done here
  - Summary of plenary discussions
    - [How to enable AI development while mitigating risks: tools and guardrails](https://github.com/SasView/sasview/wiki/ContributorCampXV_AI4DevDiscussion)
    - [How should SasView respond to the evolving use of AI in data analysis](https://github.com/SasView/sasview/wiki/ContributorCampXV_AI4UsersDiscussion)
    - [Roadmap Strategy (replacing 5 year update discussion)](https://github.com/SasView/sasview/wiki/ContributorCampXV_RoadmapDiscussion)
    - Perspectives and Tools and how to support new contributions quickly. - No formal meeting

***

***

## Discussions
- 6.2.1 Release - Paul Sharp
  - Timeline:
    - Code freeze: Friday 9th October
    - RC2 released Oct. 19: https://github.com/SasView/sasview/releases/tag/v6.2.1rc2
    - Final release: TBD ([Windows signing issue](https://github.com/SasView/sasview/issues/4160) resolved soon, dependency issues seemingly resolved)
  - 6.2.0 documentation issue for installing on ubuntu. Installed from github with pyinstaller.
    - Possibly just need to be clearer with recommended installation methods.

***

***

## PRs
### [sasview](https://github.com/SasView/sasview/pulls): 31 open, 13 in draft

***

Bug fixes and feature upgrades
  - [#4077](https://github.com/SasView/sasview/pull/4077) SASBDB export — **New; needs review**
  - [#4097](https://github.com/SasView/sasview/pull/4097) UTF-8 encoding — **New; needs review**
  - [#4124](https://github.com/SasView/sasview/pull/4124) Allow MDI area windows to be detached/reattached on demand -> refactor24
  - [#4133](https://github.com/SasView/sasview/pull/4133) Mumag refactor to refactoring branch -> refactor24
  - [#4144](https://github.com/SasView/sasview/pull/4144) Detachable Windows - how does this relate to 4151? NEEDS FINAL REVIEW (seg faults fixed?)
  - [#4151](https://github.com/SasView/sasview/pull/4151) Begin plotting refactor integration -> refactor24

***

Refactor changes

***

CI / developer tooling
  - [#3842](https://github.com/SasView/sasview/pull/3842) Add pixi configuration — Technical group to review (camp project)
  - [#3932](https://github.com/SasView/sasview/pull/3932) Attach binaries to release page on tag
  - [#4099](https://github.com/SasView/sasview/pull/4099) Allow pytest on an editable install — New follow-up after #3974 merge

***

***

### [sasmodels](https://github.com/SasView/sasmodels/pulls): 18 open, 5 in draft

***

New Models:
  - [#792](https://github.com/SasView/sasmodels/pull/792) Core shell bifrustrum model
  - [#790](https://github.com/SasView/sasmodels/pull/790) bifrustrum model
  - [#782](https://github.com/SasView/sasmodels/pull/782) Multi shell vesicle model

***

Model Improvements:
  - [#803](https://github.com/SasView/sasmodels/pull/803) Remove units from ratios in hollow prism models
  - [#791](https://github.com/SasView/sasmodels/pull/791) Broad peak model exponent handling

***

Documentation Changes:
  - [#783](https://github.com/SasView/sasmodels/pull/783) Updated Ellipsoid documentation
  - [#779](https://github.com/SasView/sasmodels/pull/779) DAB scale factor units clarification
  - [#778](https://github.com/SasView/sasmodels/pull/778) Clarifying documentation for volume fraction in hollow models
  - [#777](https://github.com/SasView/sasmodels/pull/777) Star polymer model documentation clarification
  - [#765](https://github.com/SasView/sasmodels/pull/765) View plugin model docs using sasmodels.compare

***

Others:
  - [#752](https://github.com/SasView/sasmodels/pull/752) TCCBox as an optional dependency — Reviewed by @pkienzle
  - [#764](https://github.com/SasView/sasmodels/pull/764) Adds gaussian quadrature points for adaptive integration for python - New - needs review

***

***

### [sasdata](https://github.com/SasView/sasdata/pulls): 4 open, 2 in draft
  - [#267](https://github.com/SasView/sasdata/pull/267) Data type assignment on file load (Refactor)
  - [#267](https://github.com/SasView/sasdata/pull/267) Export capabilities (Refactor)

## Help desk staffing
[https://github.com/SasView/sasview/wiki/DevNotes_HelpDesk](https://github.com/SasView/sasview/wiki/DevNotes_HelpDesk)
- Roster now runs through Dec 2026 - need secondary for January plus....

## AOB