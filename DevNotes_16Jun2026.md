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
    - Tag v0.12.0 accidentally generated. Version associated with SasView v6.2.0 will be a point release.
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

## PRs - This is a feature release, so the main focus is on new features and major changes:
### sasview
  - **MultiSlicers** by [@jellybean2004](https://github.com/jellybean2004) in  
    [#3970](https://github.com/SasView/sasview/pull/3970)

  - **SizeDistribution** by [@jellybean2004](https://github.com/jellybean2004) in         **NOT FOR 6.2.0!!**
    - [#3962](https://github.com/SasView/sasview/pull/3962) — Size Distribution calculator clean up (cleanup/type hints for new SD perspective shipping in 6.2.0)
    - [#3963](https://github.com/SasView/sasview/pull/3963) — Single kernel call for volume and intensity (fixes #3418, SD bug fix; depends on #3962)
    - [#3965](https://github.com/SasView/sasview/pull/3965) — Adds PDF report for Size Distribution (new feature for SD perspective in 6.2.0)
    - [#3967](https://github.com/SasView/sasview/pull/3967) — Fix report preview background (fixes #3964, dark mode regression — recent issue) APPROVED
  - auto upload binaries during CI if a tagged branch (needed for releases?) by [@krzywon](https://github.com/krzywon) in
    - [#3932](https://github.com/SasView/sasview/pull/3932) — Upload Binaries On Tag (CI release workflow — could be needed for release process itself)

  - Is this for 6.2?  - COULD BE - see notes in pull request
    - **Docs Cleanup** by [@llimeht](https://github.com/llimeht) in
      - [#3954](https://github.com/SasView/sasview/pull/3954) — Fix sphinx docs private members (cleans up the unreadable docs the user sees)


### sasdata

- [#202](https://github.com/SasView/sasdata/pull/202)
  - merge after hackathon

### sasmodels
  - **Add support for latest BUMPS version** - IS IT NEEDED for 6.2? by [@pkienzle](https://github.com/pkienzle) in
    - [#704](https://github.com/SasView/sasmodels/pull/704)
      - Merged to master. no need to cherry pick this as sasmodels 1.0.13 uses earlier bumps version. But should work either way

  - NOT READY BUT DISCUSSED:
    - [#704](https://github.com/SasView/sasmodels/pull/704) torus elliptical shell model. Needs some work but we should encourage the author. This is a nice model!
    - [#694](https://github.com/SasView/sasmodels/pull/694) another truncated octahedron model untouched since January
      - PK to move it to explore and then merge so it can be kept for comparison but does not end up in the releases.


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
- Covered through September

## AOB