## General updates (roundtable)
- [Refactoring Project Hackathon IV](https://github.com/SasView/sasview/wiki/RefactorHackathon%E2%80%902026%E2%80%90IV) set for Dec. 7-9
  - Planning page is up. Focus: data refactoring project. Daily check-in planned at 13:00 UTC via the usual Zoom link. Initial planning session still to be scheduled a week or two prior.
- Any SASBDB integration project updates? (Wojciech)
  - [#4077](https://github.com/SasView/sasview/pull/4077) SASBDB export core library — still open; last review is comments from @krzywon (26 Oct) suggesting most of this should live in `sascalc` rather than `qtgui`. Drafts still open: [#4078](https://github.com/SasView/sasview/pull/4078) export dialog/Tools menu, [#4079](https://github.com/SasView/sasview/pull/4079) fitting auto-fill + CorMap
- [Generic Scattering Calculator](https://github.com/SasView/sasview/wiki/DevNotes_GSC_WG) redesign working group (Wojciech)
  - Targeting a focused hackathon in 2027
  - Related merge during camp: sasview [#4185](https://github.com/SasView/sasview/pull/4185) make GSC window resizable (merged 9 Nov)
- Contributor Camp XVI — Soleil proposal: decision expected 27 November 2026; target early Nov 2027. Planning a user tutorial day prior to the meeting.
- Contributor Camp XVII — Fall 2028; Discuss options - Aarhus University, ISIS, ILL/ESRF, others [TBD]
***

***

## [Contributor Camp XV](https://github.com/SasView/sasview/wiki/ContributorCampXV) Prague, 3–9 Nov 2026 (Butler)
  - Overview
    - New Progress dashboard created (new repo: event-dashboard) which can be used for other events.
      - By the numbers (Progress Made this camp): https://www.sasview.org/event-dashboard/?event=contributor-camp-xv
    - Branches and issues cleanup (still more to do)
    - PyPi sasview organization created (thanks Piotr) and our packages moved under the umbrella
    - new ESS SasView tools moved into SasView ecosystem ((IQuana, SincCity, sassafras))
    - quite a few interesting/useful posters
    - Many PRs still need reviewing (more below)
    - Lots of bigger projects with a strong start
  - Work Organization: Two major working groups plus other ad hoc items (individual projects, release automation, bug/maintenance fixes, etc.)
    - Work accomplished:
      - infrastructure refactor and Diffraction perspective
        - 2.5 perspectives integrated and working with new data structure (mumag, Pr + invariant being worked on)
        - Loaders loading all but 4 data types correctly
        - Data explorer mostly working with new features indicating drag and drop
        - Plotting now integrated to data refactor
        - Exporters mostly done
        - GitHub merges around camp include, among others:
          - Plotting / perspectives: [#4151](https://github.com/SasView/sasview/pull/4151) plotting refactor integration, [#4166](https://github.com/SasView/sasview/pull/4166) Plotting Refactor Refactor, [#4164](https://github.com/SasView/sasview/pull/4164) inversion perspective integration, [#4186](https://github.com/SasView/sasview/pull/4186) add close button, [#4203](https://github.com/SasView/sasview/pull/4203) Esc closes perspectives, [#4232](https://github.com/SasView/sasview/pull/4232) Invariant error fix
          - Data explorer / loaders: [#4174](https://github.com/SasView/sasview/pull/4174) apply data IO changes, [#4212](https://github.com/SasView/sasview/pull/4212) apply new importer classes, [#4210](https://github.com/SasView/sasview/pull/4210) restore missing SasData import, [#4213](https://github.com/SasView/sasview/pull/4213) axes labels and units in data explorer plot, plus several ASCII advanced-loader fixes ([#4201](https://github.com/SasView/sasview/pull/4201), [#4220](https://github.com/SasView/sasview/pull/4220), [#4227](https://github.com/SasView/sasview/pull/4227), [#4229](https://github.com/SasView/sasview/pull/4229), [#4198](https://github.com/SasView/sasview/pull/4198))
          - sasdata importer work: [#249](https://github.com/SasView/sasdata/pull/249), [#255](https://github.com/SasView/sasdata/pull/255), [#256](https://github.com/SasView/sasdata/pull/256), [#258](https://github.com/SasView/sasdata/pull/258), [#260](https://github.com/SasView/sasdata/pull/260), [#262](https://github.com/SasView/sasdata/pull/262), [#264](https://github.com/SasView/sasdata/pull/264), [#266](https://github.com/SasView/sasdata/pull/266); also [#228](https://github.com/SasView/sasdata/pull/228) endianness (merged 3 Nov)
        - Diffraction, magnetic and Pol beam
          - Many working groups discussions over zoom
          - Basic plan of attack agreed
      - sasmodels rework (refactoring / marketplace vs core) [Wiki page](https://github.com/SasView/sasview/wiki/DevNotes_ModelsWG)
        - [Kanban board](https://github.com/orgs/SasView/projects/31) created including issue cleanup
        - Many old issues closed ... many left to check.
        - SasView shim removal started.
        - Sasmodels Pytorch vs numba refactor progress --- Hope to finish during the year?
        - Parameter sliders finished
        - Fix to default units on scale in docs
        - Parameter Sensitivity Analysis feature being added. Calc work moved to bumps
        - a series of new models and fixes to documentation in old models.
        - Merged around camp: [#743](https://github.com/SasView/sasmodels/pull/743) peak_voigt model, [#754]
(https://github.com/SasView/sasmodels/pull/754) UTF-8 encoding, [#784](https://github.com/SasView/sasmodels/pull/784) Guinier–Porod docs, [#785](https://github.com/SasView/sasmodels/pull/785) unified power Rg docs, [#794](https://github.com/SasView/sasmodels/pull/794) Fixes SasModels build. A number of new model and documentation PRs are still open (see PRs below).
      - other
        - Also merged: sasview [#4097](https://github.com/SasView/sasview/pull/4097) UTF-8 encoding, [#4184](https://github.com/SasView/sasview/pull/4184) restrict parameter range to physical limits for mumag, [#4189](https://github.com/SasView/sasview/pull/4189) Q resolution estimator docs, [#4221](https://github.com/SasView/sasview/pull/4221) size distribution property decorator, [#4176](https://github.com/SasView/sasview/pull/4176) add Jan Skov as contributor, plus CI/test housekeeping ([#4182](https://github.com/SasView/sasview/pull/4182), [#4183](https://github.com/SasView/sasview/pull/4183), [#4197](https://github.com/SasView/sasview/pull/4197), [#4222](https://github.com/SasView/sasview/pull/4222)).
  - Plenary discussions
    - [How to enable AI development while mitigating risks: tools and guardrails]
(https://github.com/SasView/sasview/wiki/ContributorCampXV_AI4DevDiscussion)
      - Current conclusion: every PR is the responsibility of the person submitting regardless of how it was generated. In other words the human takes full responsibility
      - Add a statement/question on PR template (still in discussion)
      - Should this be an ADR?
    - [How should SasView respond to the evolving use of AI in data analysis](https://github.com/SasView/sasview/wiki/ContributorCampXV_AI4UsersDiscussion)
      - Current conclusion: watch but nothing to do yet.
    - [Roadmap Strategy (replacing 5 year update discussion)](https://github.com/SasView/sasview/wiki/ContributorCampXV_RoadmapDiscussion)
      - what's missing, pain points and priorities.

***

***

## Discussions
- 6.2.1 Release - Paul Sharp
  - Timeline:
    - Code freeze: Friday 9th October
    - RC1 tagged 12th October (technical-meeting notes; installers were missing because Windows signing had expired)
    - RC2 released Oct. 19: https://github.com/SasView/sasview/releases/tag/v6.2.1rc2 (published assets currently include the wheel only)
    - Due to technical difficulties - starting with a serious bug in a dependency, a git tag `v6.2.1` exists, but there is **no published GitHub Release** for 6.2.1. The latest published full release remains [v6.2.0](https://github.com/SasView/sasview/releases/tag/v6.2.0) (30 July 2026).
    - Current status of final release (Paul Sharp)
  - Status of Windows signing: [#4160](https://github.com/SasView/sasview/issues/4160) is still open. 
  - Status of Dependency-pin issues discussed.
  - 6.2.0 documentation issue for installing on ubuntu. Installed from github with pyinstaller.
    - Possibly just need to be clearer with recommended installation methods. (carry-over)
  - The 6.2.1 master tracker previously cited as [#4084](https://github.com/SasView/sasview/issues/4084) now returns 404.
  - Status of conda-forge 6.2.0: [sasview-feedstock #56](https://github.com/conda-forge/sasview-feedstock/pull/56)
  - Status of pyausaxs conda/pip wheel issues

- SAS2027 - September 2027
  - User meeting area in collaboration with CCP-SAS/SHAPESPYRE
    - will need something for the program
    - There seems to be some interest in the user community for user tutorials?
    - Off line discussions at camp: travel is getting restricted - maybe satellites leading to lengthy single trips are more interesting than they used to be? 


***

***

## PRs
### [sasview](https://github.com/SasView/sasview/pulls): 31 open, 13 in draft

***

Bug fixes and feature upgrades
  - [#4077](https://github.com/SasView/sasview/pull/4077) SASBDB export core library — still open; @krzywon comments 26 Oct (should live in `sascalc` not `qtgui`); drafts [#4078](https://github.com/SasView/sasview/pull/4078), [#4079](https://github.com/SasView/sasview/pull/4079)
  - [#4180](https://github.com/SasView/sasview/pull/4180) Add AI usage questions to the pull request template — @krzywon (updated 13 Nov)
  - [#4188](https://github.com/SasView/sasview/pull/4188) 2494: advanced 2D display control — @dehoni
  - [#4205](https://github.com/SasView/sasview/pull/4205) parameter slider - alternative version (#2091) — @rozyczko (related older PR: [#3790](https://github.com/SasView/sasview/pull/3790))
  - [#4206](https://github.com/SasView/sasview/pull/4206) Remove pluginmodel.py — @krzywon
  - [#4207](https://github.com/SasView/sasview/pull/4207) 2735 polydisperse constraints in projects — @gonzalezma
  - [#4225](https://github.com/SasView/sasview/pull/4225) 4223 data operation tool — @Cristian2299
  - [#4235](https://github.com/SasView/sasview/pull/4235) Parse typed values in double precision — @butlerpd
  - [#4236](https://github.com/SasView/sasview/pull/4236) Numerical baseline tests for the fit page calculation (1 of 3 for #4216) — @butlerpd
  - From the 20 Oct agenda, now merged (do not re-review): [#4097](https://github.com/SasView/sasview/pull/4097) UTF-8 encoding, [#4151](https://github.com/SasView/sasview/pull/4151) plotting refactor integration. [#4144](https://github.com/SasView/sasview/pull/4144) and [#4133](https://github.com/SasView/sasview/pull/4133) were already recorded as merged at the 16 Oct technical meeting.

***

Refactor changes
  - [#4157](https://github.com/SasView/sasview/pull/4157) Perspective Creation Tutorial and Data Manager documentation — @jamescrake-merani
  - [#4190](https://github.com/SasView/sasview/pull/4190) Restore drag & drop functionality to the data explorer window — @klytje
  - [#4192](https://github.com/SasView/sasview/pull/4192) Add "load data" row to the DataExplorer — @klytje
  - [#4195](https://github.com/SasView/sasview/pull/4195) Restore the central send button — @klytje
  - [#4199](https://github.com/SasView/sasview/pull/4199) Add filtering logic to the DataExplorer — @klytje
  - Draft: [#4233](https://github.com/SasView/sasview/pull/4233) refactored calculators so they all are plugin-like — @rozyczko
  - Long-running draft: [#3006](https://github.com/SasView/sasview/pull/3006) Refactoring Branch

***

CI / developer tooling
  - [#3842](https://github.com/SasView/sasview/pull/3842) Add pixi configuration — Technical group to review (camp project); quiet since August
  - [#3932](https://github.com/SasView/sasview/pull/3932) Attach binaries to release page on tag — still needs review (quiet since May)
  - [#4099](https://github.com/SasView/sasview/pull/4099) Allow pytest on an editable install — follow-up after #3974 merge; status of errors? (carry-over; last update 31 Aug)

***

***

### [sasmodels](https://github.com/SasView/sasmodels/pulls): 18 open, 5 in draft

***

New Models:
  - [#792](https://github.com/SasView/sasmodels/pull/792) Core shell bifrustum model — @sara-mokhtari
  - [#790](https://github.com/SasView/sasmodels/pull/790) bifrustum model — @sara-mokhtari
  - [#782](https://github.com/SasView/sasmodels/pull/782) Multi shell vesicle model — @ursulap

***

Model Improvements:
  - [#803](https://github.com/SasView/sasmodels/pull/803) Remove units from ratios in hollow prism models — @turneradam
  - [#791](https://github.com/SasView/sasmodels/pull/791) Broad peak model exponent handling — @turneradam
  - [#781](https://github.com/SasView/sasmodels/pull/781) Support for pure python 2D models — @pkienzle

***

Documentation Changes:
  - [#783](https://github.com/SasView/sasmodels/pull/783) Updated Ellipsoid documentation — @olihammond
  - [#779](https://github.com/SasView/sasmodels/pull/779) DAB scale factor units clarification — @olihammond
  - [#778](https://github.com/SasView/sasmodels/pull/778) Clarifying documentation for volume fraction in hollow models — @olihammond
  - [#777](https://github.com/SasView/sasmodels/pull/777) Star polymer model documentation clarification — @olihammond
  - [#765](https://github.com/SasView/sasmodels/pull/765) View plugin model docs using sasmodels.compare — @pkienzle

***

Others:
  - [#752](https://github.com/SasView/sasmodels/pull/752) TCCBox as an optional dependency — Reviewed by @pkienzle (carry-over; still open)
  - [#764](https://github.com/SasView/sasmodels/pull/764) Adds gaussian quadrature points for adaptive integration for python - needs review (carry-over; last update 25 Sep)
  - From the 20 Oct agenda, now merged: [#743](https://github.com/SasView/sasmodels/pull/743) peak_voigt / peak_pseudo_Voigt (4 Nov), [#754](https://github.com/SasView/sasmodels/pull/754) UTF-8 encoding (5 Nov)

## Help desk staffing
[https://github.com/SasView/sasview/wiki/DevNotes_HelpDesk](https://github.com/SasView/sasview/wiki/DevNotes_HelpDesk)
- Roster now runs through Dec 2026 - need secondary for January plus....

## AOB