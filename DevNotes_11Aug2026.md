## General updates (roundtable)
- 6.2.0 Release is out!! Any feedback yet?
- Any technical meeting updates?(Sharp)
- Any refactoring project updates? (Sharp)
  - Refactoring hackathon [poll](https://www.when2meet.com/?37745819-Snltm) - 16th -18th September currently looking good.
- Any SASBDB integration project updates? (Wojciech)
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

## Discussions
- 6.2.1
  - Urgency/timeline?
    - release prior to contributor camp?
    - Urgency depends on severity of bugs being fixed?
  - Content?
- SAS2027
  - Should we schedule a community meeting (as in Traverse City - SAS2018)?
  - Should we think about training sessions of some kind?
- ADRs sent out for review
  - [New code should be formatted using a linter](https://github.com/orgs/SasView/discussions/3171) -- sent out on June 12

## PRs 
- Bolded are PRs dealing with serious bugs found in testing 6.2.0.
- Any high priority PRs to look at?

### [sasview](https://github.com/SasView/sasview/pulls): 26 open, 15 in draft
  - Bug fixes and feature upgrades
    - [#3913](https://github.com/SasView/sasview/pull/3913) Sasbdb load   --- Needs review (waiting for one month)
    - [#3995](https://github.com/SasView/sasview/pull/3995) Undo/redo stack for perspectives --- Needs final review (waiting for 2 months)
    - [#4046](https://github.com/SasView/sasview/pull/4046) Remove old cards in What's New --- Status? Who is taking over from Sujaya?
    - **[#4067](https://github.com/SasView/sasview/pull/4067) Fix the fit_started flag enablement** -- Waiting for @krzywon?
    - **[#4072](https://github.com/SasView/sasview/pull/4072) Don't calculate magnetic models if magnetism is not toggled**  -- Ready? @dehoni comments?
    - **[#4082](https://github.com/SasView/sasview/pull/4082) attempting to fix #4047 (composite model failures)** -- Waiting for review @butlerpd
  - CI related
    - [#4080](https://github.com/SasView/sasview/pull/4080) Enable CodeScene PR checks (minimally)  -- Needs review
    - [#3842](https://github.com/SasView/sasview/pull/3842) Add pixi configuration -- Recommend review by technical group next
    - [#3932](https://github.com/SasView/sasview/pull/3932) Attach binaries to release page on tag -- Needs Review (waiting for three months)
    - [#3947](https://github.com/SasView/sasview/pull/3947) Cancel concurrent nightly builds -- Needs Review (perhaps technical group needs to answer @llimeht concern?)
    - [#3974](https://github.com/SasView/sasview/pull/3974) Allow pytest from base project directory -- Needs final functional review by @butlerpd

### [sasmodels](https://github.com/SasView/sasmodels/pulls): 11 open, 4 in draft

  - [#719](https://github.com/SasView/sasmodels/pull/719) Aggregate and chain structure-factor models -- responses to review done. Check with @krzywon
  - [#722](https://github.com/SasView/sasmodels/pull/722) Fractal S(Q) accuracy at small Q -- Waiting for response to review
  - [#737](https://github.com/SasView/sasmodels/pull/737) Remove warnings from non-pd kernels -- functionality review requested of @butlerpd
  - [#743](https://github.com/SasView/sasmodels/pull/743) Adding peak_voigt model -- In review (on month since last activity)
  - [#748](https://github.com/SasView/sasmodels/pull/748) Enable CodeScene PR checks (minimally) -- Needs review
  - **[#749](https://github.com/SasView/sasmodels/pull/749) Fix composite model name assignement (see also sasview #4082)** -- Needs review @butlerpd
  - [#608](https://github.com/SasView/sasmodels/pull/608) Better integration  -- Recommend a review by technical and/or sasmodels groups first

### [sasdata](https://github.com/SasView/sasdata/pulls): 4 open, 3 in draft

  - [#216](https://github.com/SasView/sasdata/pull/216) Trend Object Extended Work -- Needs review (waiting for 2 months)

## Help desk staffing
[https://github.com/SasView/sasview/wiki/DevNotes_HelpDesk](https://github.com/SasView/sasview/wiki/DevNotes_HelpDesk)

## AOB