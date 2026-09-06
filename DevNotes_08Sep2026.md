## General updates (roundtable)
- Technical meeting updates (Krzywon) — [4 Sep notes](https://github.com/SasView/sasview/wiki/DevNotes_04Sep2026_Technical)
  - Presentations: SAND perspective / real-world trends (Gaudet); current status of trends vs data explorer (Crake-Merani)
  - Refactor hackathon **16–18 Sep** and James’ proposal for more specific project boards
  - 6.2.1 content and owners; conda-forge / pyausaxs packaging; camp project list
- Any refactoring project updates? (Sharp/Krzywon)
  - Hackathon 16–18 Sep — [planning page](https://github.com/SasView/sasview/wiki/RefactorHackathon-2026-III)
  - Proposed board order: finish **data explorer → plotting → perspectives** (MuMag, then Invariant; Fitting last)
  - Hope to be on perspectives by contributor camp (depends on James’ availability)
  - Trend objects: [sasdata #216](https://github.com/SasView/sasdata/pull/216) **merged 4 Sep**; follow-up draft [sasdata #227](https://github.com/SasView/sasdata/pull/227) and GUI [sasview #4107](https://github.com/SasView/sasview/pull/4107) (draft)
- Any SASBDB integration project updates? (Wojciech)
  - Draft stack on main: [#4077](https://github.com/SasView/sasview/pull/4077) export core, [#4078](https://github.com/SasView/sasview/pull/4078) export dialog/Tools menu, [#4079](https://github.com/SasView/sasview/pull/4079) fitting auto-fill + CorMap
- [Generic Scattering Calculator](https://github.com/SasView/sasview/wiki/DevNotes_GSC_WG) redesign working group (Wojciech)
  - Webpage updated; 3rd meeting still to be scheduled to finalize the concept
  - Aim: in a position to start implementation at contributor camp
- Sasmodels working group (refactoring / marketplace vs core) (Butler)
  - [Wiki page](https://github.com/SasView/sasview/wiki/DevNotes_ModelsWG)
  - [#719](https://github.com/SasView/sasmodels/pull/719) aggregate/chain S(Q) models **merged** (6 new structure-factor models)
  - Aim: in a position to start implementation at contributor camp
- Contributor Camps (Butler)
  - Camp XV — Prague, **3–9 Nov 2026** — [planning/info page](https://github.com/SasView/sasview/wiki/ContributorCampXV)
    - **Register and get travel approval**
    - Poster session — SasView usage in your research, including how AI is used or would help
      - Reminder + poster theme still to go to the developer list (Butler)
    - Expected camp projects (from technical meeting): GSC, refactoring, sasmodels rework, magnetic SANS, MCR-ALS, release automation, pixi (Marie)
    - Will start planning projects, boards, and discussions
  - Camp XVI — Soleil submitted — decision late Sep / early Oct — target early Nov 2027
- Integrating COSMiCS (https://lnkd.in/d4jRffRd) into SasView (Lars)

## Discussions
- 6.2.1
  - Target: **mid–late October**, before contributor camp
  - [Master issue](https://github.com/SasView/sasview/issues/4084) — **6 of 12** tracker items closed
  - Closed since last meeting: magnetism always-on ([#4071](https://github.com/SasView/sasview/issues/4071) / [#4072](https://github.com/SasView/sasview/pull/4072)), composite models ([#4074](https://github.com/SasView/sasview/issues/4074) / [#4082](https://github.com/SasView/sasview/pull/4082) + sasmodels [#749](https://github.com/SasView/sasmodels/pull/749)), core_multi_shell ([#4085](https://github.com/SasView/sasview/issues/4085) / sasmodels [#751](https://github.com/SasView/sasmodels/pull/751)), What’s New cards ([#3985](https://github.com/SasView/sasview/issues/3985) / [#4086](https://github.com/SasView/sasview/pull/4086)), bumps `VarStats.label` ([#3977](https://github.com/SasView/sasview/issues/3977) / [#4098](https://github.com/SasView/sasview/pull/4098)), resolution demo (sasmodels [#753](https://github.com/SasView/sasmodels/issues/753) / [#755](https://github.com/SasView/sasmodels/pull/755))
  - Still open on the tracker:
    - [#4081](https://github.com/SasView/sasview/issues/4081) Multiple / batch slicing incompatibilities — no PR
    - [#3993](https://github.com/SasView/sasview/issues/3993) Leftover crumbs when renaming a model
    - [#3986](https://github.com/SasView/sasview/issues/3986) Invariant upgrade part II
    - [#3981](https://github.com/SasView/sasview/issues/3981) Pinned deps not used for release-branch PR builds
    - [#4108](https://github.com/SasView/sasview/issues/4108) Form-factor plugin docs (pure-Python P(Q)) — new
    - [#4109](https://github.com/SasView/sasview/issues/4109) Plugin model error — PR [#4111](https://github.com/SasView/sasview/pull/4111)
  - Also in flight / discussed for 6.2.1:
    - **[#4067](https://github.com/SasView/sasview/pull/4067)** `fit_started` flag — Krzywon tested, wants more before approve; reviewer now Butler
    - **[#4110](https://github.com/SasView/sasview/pull/4110)** ghost polydispersity comboboxes ([#4105](https://github.com/SasView/sasview/issues/4105), found after #4072)
    - sasmodels [#722](https://github.com/SasView/sasmodels/pull/722) fractal S(Q) at small Q — listed at technical meeting
    - Include newly merged models from [#719](https://github.com/SasView/sasmodels/pull/719)?
  - Packaging leftovers from technical meeting:
    - conda-forge 6.2.0: [sasview-feedstock #56](https://github.com/conda-forge/sasview-feedstock/pull/56) still open (Azure/GHA failed; automerge blocked)
    - pyausaxs: no conda build; pip wheel issues on Intel Macs — James/Marie + Christian — status?
- SAS2027
  - September 2027
  - Nothing definitive yet; keep in the back of our minds
- Context files in the repo (from technical meeting) — if time

## PRs
- Bolded are serious 6.2.0-testing / 6.2.1 bugs.
- Any high-priority PRs to look at?

### [sasview](https://github.com/SasView/sasview/pulls): 24 open, 14 in draft
- Bug fixes and feature upgrades
  - [#3995](https://github.com/SasView/sasview/pull/3995) Undo/redo stack for perspectives — Reviewer now James; still could use a second look
  - **[#4067](https://github.com/SasView/sasview/pull/4067) Fix the fit_started flag enablement** — Krzywon: works, wants more testing; assigned to Butler
  - **[#4110](https://github.com/SasView/sasview/pull/4110) Ghost polydispersity function comboboxes (#4105)** — New; needs review
  - **[#4111](https://github.com/SasView/sasview/pull/4111) App-wide event filter / plugin model error (#4109)** — New; needs review
  - [#4087](https://github.com/SasView/sasview/pull/4087) Flatpak automated update script — Still waiting for review (updated 3 Sep)
  - [#4097](https://github.com/SasView/sasview/pull/4097) UTF-8 encoding — New; needs review
  - [#4077](https://github.com/SasView/sasview/pull/4077) / [#4078](https://github.com/SasView/sasview/pull/4078) / [#4079](https://github.com/SasView/sasview/pull/4079) SASBDB export + fitting — Drafts
- CI / developer tooling
  - [#4080](https://github.com/SasView/sasview/pull/4080) Enable CodeScene PR checks (minimally) — Needs review
  - [#3842](https://github.com/SasView/sasview/pull/3842) Add pixi configuration — Technical group to review (camp project)
  - [#3932](https://github.com/SasView/sasview/pull/3932) Attach binaries to release page on tag — Still needs review (quiet since May)
  - [#4099](https://github.com/SasView/sasview/pull/4099) Allow pytest on an editable install — New follow-up after #3974 merge
- Merged since 25 Aug: [#4072](https://github.com/SasView/sasview/pull/4072) magnetism off, [#4082](https://github.com/SasView/sasview/pull/4082) composite models, [#3974](https://github.com/SasView/sasview/pull/3974) pytest from repo root, [#4086](https://github.com/SasView/sasview/pull/4086) What’s New, [#4098](https://github.com/SasView/sasview/pull/4098) VarStats
- Closed without merge: [#3947](https://github.com/SasView/sasview/pull/3947) cancel concurrent nightlies (25 Aug)

### [sasmodels](https://github.com/SasView/sasmodels/pulls): 9 open, 4 in draft
  - [#722](https://github.com/SasView/sasmodels/pull/722) Fractal S(Q) accuracy at small Q — Reviewer Yun; waiting on review response; candidate for 6.2.1
  - [#743](https://github.com/SasView/sasmodels/pull/743) Adding peak_voigt model — In review (activity 28 Aug)
  - [#748](https://github.com/SasView/sasmodels/pull/748) Enable CodeScene PR checks (minimally) — Needs review
  - [#752](https://github.com/SasView/sasmodels/pull/752) TCCBox as an optional dependency — Reviewed by @pkienzle
  - [#754](https://github.com/SasView/sasmodels/pull/754) UTF-8 encoding — New; needs review
  - Merged since 25 Aug: [#749](https://github.com/SasView/sasmodels/pull/749) composite names, [#751](https://github.com/SasView/sasmodels/pull/751) multiplicity, [#719](https://github.com/SasView/sasmodels/pull/719) aggregate/chain S(Q), [#755](https://github.com/SasView/sasmodels/pull/755) radial slit demo

### [sasdata](https://github.com/SasView/sasdata/pulls): 3 open, 3 in draft
  - [#227](https://github.com/SasView/sasdata/pull/227) Trend improvements — Draft (4 Sep, after #216 merge)
  - [#216](https://github.com/SasView/sasdata/pull/216) Trend object extended work — **Merged 4 Sep**

## Help desk staffing
[https://github.com/SasView/sasview/wiki/DevNotes_HelpDesk](https://github.com/SasView/sasview/wiki/DevNotes_HelpDesk)
- Sep: Jeff (primary) / Marianne
- Oct: Marianne / Paul Butler — already filled
- Roster now runs through Jan 2027; confirm Nov+ if needed

## AOB