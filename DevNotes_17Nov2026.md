## General updates (roundtable)
- [Refactoring Project Hackathon IV](https://github.com/SasView/sasview/wiki/RefactorHackathon%E2%80%902026%E2%80%90IV) set for Dec. 7-9
  - Planning page is up. Focus: data refactoring project. Daily check-in planned at 13:00 UTC via the usual Zoom link. Initial planning session still to be scheduled a week or two prior.
- Any SASBDB integration project updates? (Wojciech)
  - [#4077](https://github.com/SasView/sasview/pull/4077) SASBDB export core library — still open; last review is comments from @krzywon (26 Oct) suggesting most of this should live in `sascalc` rather than `qtgui`. Drafts still open: [#4078](https://github.com/SasView/sasview/pull/4078) export dialog/Tools menu, [#4079](https://github.com/SasView/sasview/pull/4079) fitting auto-fill + CorMap
- [Generic Scattering Calculator](https://github.com/SasView/sasview/wiki/DevNotes_GSC_WG) redesign working group (Wojciech)
  - Targeting a focused hackathon in 2027
  - Related merge during camp: sasview [#4185](https://github.com/SasView/sasview/pull/4185) make GSC window resizable (merged 9 Nov)
- Contributor Camp XVI — Soleil proposal: decision expected late November 2026; target early Nov 2027 (carry-over from 20 Oct). Status? [TBD]
***

***

## [Contributor Camp XV](https://github.com/SasView/sasview/wiki/ContributorCampXV) Prague, 3–9 Nov 2026 (Butler)
  - Progress Made: https://www.sasview.org/event-dashboard/?event=contributor-camp-xv
    - Many PRs still need reviewing (more below)
  - Work Organization: Two major working groups plus other ad hoc items (individual projects, release automation, bug/maintenance fixes, etc.)
    - Work accomplished:
      - infrastructure refactor and Diffraction perspective
        - **TODO** List all work done here (working-group leads). GitHub merges around camp include, among others:
          - Plotting / perspectives: [#4151](https://github.com/SasView/sasview/pull/4151) plotting refactor integration, [#4166](https://github.com/SasView/sasview/pull/4166) Plotting Refactor Refactor, [#4164](https://github.com/SasView/sasview/pull/4164) inversion perspective integration, [#4186](https://github.com/SasView/sasview/pull/4186) add close button, [#4203](https://github.com/SasView/sasview/pull/4203) Esc closes perspectives, [#4232](https://github.com/SasView/sasview/pull/4232) Invariant error fix
          - Data explorer / loaders: [#4174](https://github.com/SasView/sasview/pull/4174) apply data IO changes, [#4212](https://github.com/SasView/sasview/pull/4212) apply new importer classes, [#4210](https://github.com/SasView/sasview/pull/4210) restore missing SasData import, [#4213](https://github.com/SasView/sasview/pull/4213) axes labels and units in data explorer plot, plus several ASCII advanced-loader fixes ([#4201](https://github.com/SasView/sasview/pull/4201), [#4220](https://github.com/SasView/sasview/pull/4220), [#4227](https://github.com/SasView/sasview/pull/4227), [#4229](https://github.com/SasView/sasview/pull/4229), [#4198](https://github.com/SasView/sasview/pull/4198))
          - sasdata importer work: [#249](https://github.com/SasView/sasdata/pull/249), [#255](https://github.com/SasView/sasdata/pull/255), [#256](https://github.com/SasView/sasdata/pull/256), [#258](https://github.com/SasView/sasdata/pull/258), [#260](https://github.com/SasView/sasdata/pull/260), [#262](https://github.com/SasView/sasdata/pull/262), [#264](https://github.com/SasView/sasdata/pull/264), [#266](https://github.com/SasView/sasdata/pull/266); also [#228](https://github.com/SasView/sasdata/pull/228) endianness (merged 3 Nov)
      - sasmodels rework (refactoring / marketplace vs core) [Wiki page](https://github.com/SasView/sasview/wiki/DevNotes_ModelsWG)
        - **TODO** List all work done here (working-group leads). Merged around camp: [#743](https://github.com/SasView/sasmodels/pull/743) peak_voigt model, [#754](https://github.com/SasView/sasmodels/pull/754) UTF-8 encoding, [#784](https://github.com/SasView/sasmodels/pull/784) Guinier–Porod docs, [#785](https://github.com/SasView/sasmodels/pull/785) unified power Rg docs, [#794](https://github.com/SasView/sasmodels/pull/794) Fixes SasModels build. A number of new model and documentation PRs are still open (see PRs below).
      - other
        - **TODO** List all work done here. Also merged: sasview [#4097](https://github.com/SasView/sasview/pull/4097) UTF-8 encoding, [#4184](https://github.com/SasView/sasview/pull/4184) restrict parameter range to physical limits, [#4189](https://github.com/SasView/sasview/pull/4189) Q resolution estimator docs, [#4221](https://github.com/SasView/sasview/pull/4221) size distribution property decorator, [#4176](https://github.com/SasView/sasview/pull/4176) add Jan Skov as contributor, plus CI/test housekeeping ([#4182](https://github.com/SasView/sasview/pull/4182), [#4183](https://github.com/SasView/sasview/pull/4183), [#4197](https://github.com/SasView/sasview/pull/4197), [#4222](https://github.com/SasView/sasview/pull/4222)). Activity also landed in sibling repos during camp (IQuana, SincCity, sassafras); [TBD] whether to summarise here.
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
    - RC1 tagged 12th October (technical-meeting notes; installers were missing because Windows signing had expired)
    - RC2 released Oct. 19: https://github.com/SasView/sasview/releases/tag/v6.2.1rc2 (published assets currently include the wheel only)
    - A git tag `v6.2.1` exists, but there is **no published GitHub Release** for 6.2.1. The latest published full release remains [v6.2.0](https://github.com/SasView/sasview/releases/tag/v6.2.0) (30 July 2026). Status of the `v6.2.1` tag / whether a release is about to be published: [TBD]
    - Final release: TBD
  - Windows signing: [#4160](https://github.com/SasView/sasview/issues/4160) is still open. Last GitHub comment (20 Oct, @rozyczko) said the certificate was still being acquired and should be ready by the end of the following week. The 30 Oct technical meeting recorded “Certificate renewed!” and that secrets were to be updated in the repositories during or before camp. Current status of signing and secrets: [TBD]
  - Dependency-pin issues discussed before camp were described on the existing 17 Nov wiki draft as “seemingly resolved” — confirm with Paul Sharp. [TBD]
  - 6.2.0 documentation issue for installing on ubuntu. Installed from github with pyinstaller.
    - Possibly just need to be clearer with recommended installation methods. (carry-over)
  - The 6.2.1 master tracker previously cited as [#4084](https://github.com/SasView/sasview/issues/4084) now returns 404. Current tracker / remaining open items: [TBD]
  - Packaging leftovers from earlier meetings (status since 20 Oct not verified):
    - conda-forge 6.2.0: [sasview-feedstock #56](https://github.com/conda-forge/sasview-feedstock/pull/56) — [TBD]
    - pyausaxs conda/pip wheel issues — [TBD]

- SAS2027 (carry-over from 20 Oct)
  - September 2027
  - Talk/presentation and user meeting area (instead of a booth); possible collaboration with CCP-SAS/SHAPESPYRE — room was reported as confirmed on 20 Oct. Any further updates? [TBD]

- Improving/adding to Developer documentation beyond docstrings (James) (carry-over from 20 Oct)
  - James adding rst files for top-level overviews. Status? [TBD]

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