## General updates (roundtable)
- [Refactoring Project Hackathon IV](https://github.com/SasView/sasview/wiki/RefactorHackathon%E2%80%902026%E2%80%90IV) set for Dec. 7th-9th
  - Daily check ins at 9am EST, 2pm GMT, 3pm CET via the usual Zoom link.
  - Two big discussion topics:
    - How to better manage the increasingly unwieldy refactoring branches, particularly as work is now being added to both SasData and SasView, with both repos also receiving updates to their main branches.
    - Clarifying the role of the `SasData`, `SasMeasurement`, and `SasDerivedMeasurement` data objects, and how they will be implemented in both SasView and SasData.
  - Also planning on leftover work from Contributor Camp.
  - Kristian's work
- Any SASBDB integration project updates? (Wojciech)
  - [#4077](https://github.com/SasView/sasview/pull/4077) SASBDB export core library — still open; last review is comments from Jeff (26 Oct) suggesting most of this should live in `sascalc` rather than `qtgui`. Drafts still open: [#4078](https://github.com/SasView/sasview/pull/4078) export dialog/Tools menu, [#4079](https://github.com/SasView/sasview/pull/4079) fitting auto-fill + CorMap
- [Generic Scattering Calculator](https://github.com/SasView/sasview/wiki/DevNotes_GSC_WG) redesign working group (Wojciech)
  - Targeting a focused hackathon in 2027 - Mikhail Lund 
  - Engaging with Piotr on SincCity
- Contributor Camp XVI — Soleil proposal: decision expected 27 November 2026; target early Nov 2027. Planning a user tutorial day prior to the meeting.
  - We have a yes! Week of Nov. 8th
  - Training/introductions on Nov. 8th, camp proper starts on Nov. 9th
  - Visit to SAXS beamline
- Contributor Camp XVII — Fall 2028; Discuss options - Aarhus University, ISIS, ILL/ESRF, others [TBD]
  - Explore idea of Aarhus with Jan Skov Petersen first.

## Discussions
- 6.2.1 Release - Paul Sharp
  - This work was set aside for the contributor camp.
  - A new [release candidate](https://github.com/SasView/sasview/releases/tag/v6.2.1rc3) is now available
    - Note that installers will be added at a later date (hopefully this week).
  - Please test and provide feedback!
  - Release date: Early December (most likely 11th December)
  - Release Candidate 1 came out on 12th October (installers were missing because Windows signing had expired)
  - Release Candidate 2 was tagged, but the release binaries had issues (led to a banned github account!)
    - There are no installers for Release Candidate 1 or 2.
  - Due to technical difficulties - starting with a serious bug in a dependency, a git tag `v6.2.1` exists, but there is **no published GitHub Release** for 6.2.1. The latest published full release remains [v6.2.0](https://github.com/SasView/sasview/releases/tag/v6.2.0) (30 July 2026).
    - The 6.2.1 master tracker previously cited as [#4084](https://github.com/SasView/sasview/issues/4084) now returns 404.
  - Because of this, dependency pins were updated, and CI fixes were also included.
  - Signing Certificate renewed! Likely a one-off issue due to changes in purchasing. Future updates are likely to be seamless.
    - Secrets were updated in the repositories during the contributor camp, still need to verify they work properly.
    - Still have Windows installer not properly signed.

- SAS2027 - September 2027
  - User meeting area in collaboration with CCP-SAS/SHAPESPYRE
    - will need something for the program
    - There seems to be some interest in the user community for user tutorials?
    - Off line discussions at camp: travel is getting restricted - maybe satellites leading to lengthy single trips are more interesting than they used to be?

- AI Discussion - James Crake-Merani
  - Do we need an AI policy for SasView?
    - Can we take inspiration from the Mantid [AI policy](https://github.com/mantidproject/mantid/blob/main/AI_POLICY.md) and [AGENTS.md](https://github.com/mantidproject/mantid/blob/main/AGENTS.md)
    - How can a developer tell that code does not breach copyright?
    - Higher-quality LLMs do take account of licences for linking modules - e.g. Claude noticed a licence mismatch - maybe make this explicit ourselves.
    - Want to push this soon given the rise of AI in software.
    - Need to make sure PRs remain a sensible size, so high-quality reviews are possible - check existing SasView guidance.
    - Can we include existing developer guidance from the wiki?
  - The Mantid policy has some good broad ideas, but is perhaps too specific in places. We will collate and examine alternative policies in the technical meeting on 11th December.

- CI Discussion
  - A **very** lot of time was taken up both at the contributor camp and since in trying to fix our CI.
  - The CI was broken in the following ways:
    - Development dependencies for SasData and SasModels that support python 3.15 were not propagated through to the final build
    - Changes to SasModels broke tests in SasView, without a timely fix being applied 
      - (IMV, a **very** poorly designed test is the bigger issue here)
    - Incorporating the SasData refactoring project into SasView breaks the tests.
      - I am extremely keen that we do not xfail the test suite into oblivion. Hence, I think a halfway measure of supporting both data types is preferable (see for example [#4197](https://github.com/SasView/sasview/pull/4197))
    - Skipped/xfailed tests are not reviewed - I was able to re-enable some now passing tests.
    - The code to use pinned dependencies for release branches did not work properly.
  - It is still the case that wheels are built for SasData and SasModels that can are discarded if a particular version of either library is specified.
    - Do we still need to build the separate wheels?
  - The refactor branch CI is also still broken.
    - I have a rebase that solves the CI issues, but now exposes failing GUI tests. I am currently unable to force push the rebased branch - have permissions been changed recently?
    - This is due to changes made during the contributor camp as part of discussions about rebase vs merge. These points will be further examined in the technical meeting on 11th December.
    - For now, we will look at cherry-picking CI fixes.
  - We are rapidly approaching the point where we will need to invest considerable time in an extensive refactor of our CI. In particular, we should look to make use of Actions in the github marketplace to replace jobs we are doing manually.
  - Does anyone want to look at this?
  - Please remember the [SasView golden rule](https://github.com/SasView/sasview/wiki/DevNotes_DevGuide_CodingRules#Golden-Rule). If the CI is broken and you cannot fix it, reach out to another developer for assistance.

- Noting both for the refactoring project and CI that we tend to merge commits from PRs directly, resulting in a large number of commits being added to both main/master and refactoring branches. However, our [developer guides](https://github.com/SasView/sasview/wiki/DevNotes_DevGuide_CodingRules#GIT) recommend squashing the commits from pull requests into one when merging.
  - Taking a squash approach may help prevent the problems we have in these areas. Can we apply this approach to past PRs?

## PRs

- **These PRs should be updated to incorporate the CI fixes done at the camp**

### [sasview](https://github.com/SasView/sasview/pulls): 32 open, 13 in draft

Bug fixes and feature upgrades
  - [#4077](https://github.com/SasView/sasview/pull/4077) SASBDB export core library — still open; [@krzywon](https://github.com/krzywon) comments 26 Oct (should live in `sascalc` not `qtgui`); drafts [#4078](https://github.com/SasView/sasview/pull/4078), [#4079](https://github.com/SasView/sasview/pull/4079)
  - [#4180](https://github.com/SasView/sasview/pull/4180) Add AI usage questions to the pull request template - Feedback very welcome here!
  - [#4188](https://github.com/SasView/sasview/pull/4188) 2494: advanced 2D display control
  - [#4205](https://github.com/SasView/sasview/pull/4205) parameter slider - alternative version (#2091) (related older PR: [#3790](https://github.com/SasView/sasview/pull/3790))
  - [#4206](https://github.com/SasView/sasview/pull/4206) Remove pluginmodel.py - [@krzywon](https://github.com/krzywon) please update this PR so it can be merged.
  - [#4207](https://github.com/SasView/sasview/pull/4207) 2735 polydisperse constraints in projects
  - [#4225](https://github.com/SasView/sasview/pull/4225) 4223 data operation tool
  - [#4235](https://github.com/SasView/sasview/pull/4235) Parse typed values in double precision
  - [#4236](https://github.com/SasView/sasview/pull/4236) Numerical baseline tests for the fit page calculation (1 of 3 for #4216)

Refactor changes
  - [#4157](https://github.com/SasView/sasview/pull/4157) Perspective Creation Tutorial and Data Manager documentation
  - [#4192](https://github.com/SasView/sasview/pull/4192) Add "load data" row to the DataExplorer
  - [#4195](https://github.com/SasView/sasview/pull/4195) Restore the central send button - approved, but stacked on [#4192](https://github.com/SasView/sasview/pull/4192)
  - [#4243](https://github.com/SasView/sasview/pull/4243) Remove the mouse button signal argument
  - [#4249](https://github.com/SasView/sasview/pull/4249) Remove separate theory class
  - Draft: [#4199](https://github.com/SasView/sasview/pull/4199) Add filtering logic to the DataExplorer
  - Draft: [#4233](https://github.com/SasView/sasview/pull/4233) refactored calculators so they all are plugin-like
  - Long-running draft: [#3006](https://github.com/SasView/sasview/pull/3006) Refactoring Branch

CI / developer tooling
  - [#3842](https://github.com/SasView/sasview/pull/3842) Add pixi configuration — Technical group to review (camp project); quiet since August
  - [#3932](https://github.com/SasView/sasview/pull/3932) Attach binaries to release page on tag — still needs review (quiet since May) - [@ps1401](https://github.com/ps1401) to review after 6.2.1 release
  - [#4099](https://github.com/SasView/sasview/pull/4099) Allow pytest on an editable install — follow-up after #3974 merge; status of errors? (carry-over; last update 31 Aug)

### [sasmodels](https://github.com/SasView/sasmodels/pulls): 26 open, 5 in draft

- Github user [@CAOShurong](https://github.com/CAOShurong) has submitted seven PRs to SasModels that should be discussed in detail.
  - The PRs will be examined further, we will hold off on running CI and merging until we have a better handle on the nature of the contributions.

New Models:
  - [#792](https://github.com/SasView/sasmodels/pull/792) Core shell bifrustum model
  - [#790](https://github.com/SasView/sasmodels/pull/790) bifrustum model
  - [#782](https://github.com/SasView/sasmodels/pull/782) Multi shell vesicle model

Model Improvements:
  - [#803](https://github.com/SasView/sasmodels/pull/803) Remove units from ratios in hollow prism models
  - [#791](https://github.com/SasView/sasmodels/pull/791) Broad peak model exponent handling
  - [#781](https://github.com/SasView/sasmodels/pull/781) Support for pure python 2D models

Documentation Changes:
  - [#783](https://github.com/SasView/sasmodels/pull/783) Updated Ellipsoid documentation
  - [#779](https://github.com/SasView/sasmodels/pull/779) DAB scale factor units clarification
  - [#778](https://github.com/SasView/sasmodels/pull/778) Clarifying documentation for volume fraction in hollow models
  - [#777](https://github.com/SasView/sasmodels/pull/777) Star polymer model documentation clarification
  - [#765](https://github.com/SasView/sasmodels/pull/765) View plugin model docs using sasmodels.compare

Others:
  - [#752](https://github.com/SasView/sasmodels/pull/752) TCCBox as an optional dependency — Reviewed by [@pkienzle](https://github.com/pkienzle) (carry-over; still open)
  - [#764](https://github.com/SasView/sasmodels/pull/764) Adds gaussian quadrature points for adaptive integration for python - needs review (carry-over; last update 25 Sep)

## Help desk staffing
[https://github.com/SasView/sasview/wiki/DevNotes_HelpDesk](https://github.com/SasView/sasview/wiki/DevNotes_HelpDesk)
- Roster now runs through Dec 2026 - need secondary for February plus....

## AOB