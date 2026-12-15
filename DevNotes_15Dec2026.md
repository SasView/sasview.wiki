## General updates (roundtable)
- LAST MEETING OF THE YEAR - next meeting: Jan 12, 2027
- Refactoring Project update and next Hackathon
  - See branch management discussion below - this is becoming critical
  - Hope to have the next hackathon late Feb or early March.
  - Potentially aim for an alpha release shortly after the hackathon
- Any SASBDB integration project updates? (Wojciech)
  - [#4077](https://github.com/SasView/sasview/pull/4077) SASBDB export core library — still open; last review is comments from Jeff (26 Oct) suggesting most of this should live in `sascalc` rather than `qtgui`. Drafts still open: [#4078](https://github.com/SasView/sasview/pull/4078) export dialog/Tools menu, [#4079](https://github.com/SasView/sasview/pull/4079) fitting auto-fill + CorMap
  - This will be prioritized for a while, partly as it may be used in future funding requests
- [Generic Scattering Calculator](https://github.com/SasView/sasview/wiki/DevNotes_GSC_WG) redesign working group (Wojciech)
  - May have to go on back burner for a while
  - Still targeting a focused hackathon in 2027 with Mikhail Lund's project if possible. If not there are thoughts on moving forward anyway
  - Engaging with Piotr on SincCity
  - NOTE: Any refactoring should co-ordinate with the data/plotting refactor project to minimize duplication of effort.
- Contributor Camp XVI — Soleil week of Nov 9-15, 2027
  - Training/introductions on Nov. 8th, camp proper starts on Nov. 9th
  - Visit to SAXS beamline
  - Planning starts in the New Year
- Contributor Camp XVII — Fall 2028; current options under discussion: Aarhus University, ISIS, and ILL/ESRF
  - Paul Butler to start reaching out to ISIS and Jan Skov in mid January to gather information and better understands

## Discussions
- 6.2.1 Release - Paul Sharp
  - Release is out:
    - installers are available
    - PS to hit "publish" to Zenodo and, docs to website and update the latestversion.json on github.io
    - JK to update website and add news item on website
  - Any issues noted yet?
  - Do we need an announcement?
- 6.3.0 planning/aspriration - Paul Sharp/Jeff Krzywon
  - Looking for a March 2027 release
  - But first need to identify a release manager and then a code freeze date etc.
- SAS2027 - September 2027
  - User meeting area in collaboration with CCP-SAS/SHAPESPYRE
  - Will need to flesh out plan early in the new year
    - This would be a great opportunity to introduce 7.0 and get feedback
- Refactoring branches and sasview 7.x vs 6.x
  - Proposal:
    - each repo has an independent release cycle (mostly true already) and follows strict semantic versioning
    - sasdata refactor does not yet remove anything so plan to merge it into main soonish
      - All new features added to sasview or sasmodels should use the refactored sasdata not the legacy sasdata calls?
  - Questions:
    - How do we announce deprecation of old sasdata calls?
    - How do we handle the plotting refactor (sasview refactor)
- Identifying maintenance vs feature work and ISIS tags
- AI Discussion continued - agreed that this should be an ongoing discussion
  - Basic: Human is responsible for whatever they submit regardless of how generated: https://github.com/SasView/sasview/pull/4285
    - How much explanation of what that means to us should be codified?
    - How much beyond that should we add and codify
  - Things to keep in mind:
    - What is the goal (minimize burden on reviewing? other?)
    - What can we enforce (I.e. actually makes a difference)
    - Balancing raising the barrier to entry against drowning in bad code to review.

## PRs
We are collecting a rather large body of Pull Requests that need addressing. Given all the holidays and end of year leave these will probably not be fully addressed till the New Year, but finishing off the contributor camp PR at least should be a very high priority. particularly with the hope for a 6.3 release in March/April 2027!

- **These PRs should be updated to incorporate the CI fixes done at the camp**

### [sasview](https://github.com/SasView/sasview/pulls): 36 open, 12 in draft

AI policy
  - [4285](https://github.com/SasView/sasview/pull/4285) Add AI policy
Bug fixes and feature upgrades
  - [#4077](https://github.com/SasView/sasview/pull/4077) SASBDB export core library — still open; [@krzywon](https://github.com/krzywon) comments 26 Oct (should live in `sascalc` not `qtgui`); drafts [#4078](https://github.com/SasView/sasview/pull/4078), [#4079](https://github.com/SasView/sasview/pull/4079)
  - [#4180](https://github.com/SasView/sasview/pull/4180) Add AI usage questions to the pull request template - Feedback very welcome here!
  - [#4188](https://github.com/SasView/sasview/pull/4188) 2494: advanced 2D display control
  - [#3790](https://github.com/SasView/sasview/pull/3790) parameter slider (alternative PR: [#4205](https://github.com/SasView/sasview/pull/4205) probably no longer needed)
  - [#4206](https://github.com/SasView/sasview/pull/4206) Remove pluginmodel.py - [@krzywon](https://github.com/krzywon) please update this PR so it can be merged.
  - [#4225](https://github.com/SasView/sasview/pull/4225) 4223 data operation tool
  - [#4235](https://github.com/SasView/sasview/pull/4235) Parse typed values in double precision
  - [#4236](https://github.com/SasView/sasview/pull/4236) Numerical baseline tests for the fit page calculation (1 of 3 for #4216)
  - [#4279](https://github.com/SasView/sasview/pull/4279) simple model-view refactor of the FittingWidget

Refactor changes
  - [#4157](https://github.com/SasView/sasview/pull/4157) Perspective Creation Tutorial and Data Manager documentation
(https://github.com/SasView/sasview/pull/4192)
  - [#4243](https://github.com/SasView/sasview/pull/4243) Remove the mouse button signal argument
  - [#4249](https://github.com/SasView/sasview/pull/4249) Remove separate theory class
  - [#4233](https://github.com/SasView/sasview/pull/4233) refactored calculators so they all are plugin-like
  - [#4261](https://github.com/SasView/sasview/pull/4261) fitting perspective remove tabs
  - [#4263](https://github.com/SasView/sasview/pull/4263) Incorporates changes to "MuMagLib.py
  - [#4265](https://github.com/SasView/sasview/pull/4265) Introduce DataReferences to the Data Explorer
  - [#4266](https://github.com/SasView/sasview/pull/4266) QThreadPool implementation for file load and fitting
  - [#4275](https://github.com/SasView/sasview/pull/4275) initial version of the 2D plotting subsystem
  - [#4278](https://github.com/SasView/sasview/pull/4278) Initial Fitting Perspective Refactor Implementation
  - Long-running draft: [#3006](https://github.com/SasView/sasview/pull/3006) Refactoring Branch

CI / developer tooling
  - [#3842](https://github.com/SasView/sasview/pull/3842) Add pixi configuration — Technical group to review (camp project); quiet since August
  - [#3932](https://github.com/SasView/sasview/pull/3932) Attach binaries to release page on tag — still needs review (quiet since May) - [@ps1401](https://github.com/ps1401) to review after 6.2.1 release
  - [#4099](https://github.com/SasView/sasview/pull/4099) Allow pytest on an editable install — follow-up after #3974 merge; status of errors? (carry-over; last update 31 Aug)

### [sasmodels](https://github.com/SasView/sasmodels/pulls): 27 open, 6 in draft

- Github user [@CAOShurong](https://github.com/CAOShurong) has submitted seven PRs to SasModels that should be discussed in detail.
  - The PRs will be examined further, we will hold off on running CI and merging until we have a better handle on the nature of the contributions.

New Models:
  - [#792](https://github.com/SasView/sasmodels/pull/792) Core shell bifrustum model
  - [#790](https://github.com/SasView/sasmodels/pull/790) bifrustum model
  - [#782](https://github.com/SasView/sasmodels/pull/782) Multi shell vesicle model

Model Improvements:
  - [#803](https://github.com/SasView/sasmodels/pull/803) Remove units from ratios in hollow prism models
  - [#791](https://github.com/SasView/sasmodels/pull/791) Broad peak model exponent handling
  - DRAFT [#781](https://github.com/SasView/sasmodels/pull/781) Support for pure python 2D models
  - [#812](https://github.com/SasView/sasmodels/pull/812) sasmodels.compare -random was broken for core_multi_shell and others

Documentation Changes:
  - [#783](https://github.com/SasView/sasmodels/pull/783) Updated Ellipsoid documentation
  - [#779](https://github.com/SasView/sasmodels/pull/779) DAB scale factor units clarification
  - [#778](https://github.com/SasView/sasmodels/pull/778) Clarifying documentation for volume fraction in hollow models
  - [#777](https://github.com/SasView/sasmodels/pull/777) Star polymer model documentation clarification
  - [#765](https://github.com/SasView/sasmodels/pull/765) View plugin model docs using sasmodels.compare

Others:
  - [#752](https://github.com/SasView/sasmodels/pull/752) TCCBox as an optional dependency — Reviewed by [@pkienzle](https://github.com/pkienzle) (carry-over; still open)
  - [#764](https://github.com/SasView/sasmodels/pull/764) Adds gaussian quadrature points for adaptive integration for python - needs review (carry-over; last update 25 Sep)
  - [#813](https://github.com/SasView/sasmodels/pull/813) Add parameter name categories with a CI check

## Help desk staffing
[https://github.com/SasView/sasview/wiki/DevNotes_HelpDesk](https://github.com/SasView/sasview/wiki/DevNotes_HelpDesk)
- Roster now runs through April 2027 - need secondary for May plus.... THANKS

## AOB
- Should we enforce 2 factor authentication at the organization level? or is that already enforces - a security measure
- Should we start pruning out contributor accounts that have not contributed in "a long time" - a security measure