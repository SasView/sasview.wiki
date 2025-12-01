**General Updates**
* The contributor camp took place on Nov 10th-17th - please share the LinkedIn posts with your networks.

**6.1.2 Release**
* We have a [6.1.2 branch](https://github.com/SasView/sasview/tree/release-6.1.2) containing three commits fixing bugs in the 6.1.1 release.
* Paul Butler has proposed we add these fixes to the documentation and plugins ONLY to a quick 6.1.2 release - should we proceed with this now?
* Do we need to consider a 6.1.3 release or do we leave things to the 6.2 release at a later date?

**Contributor Camp Debrief**

* We have around 10 [PRs](https://github.com/SasView/sasview/pulls) open from the contributor camp. What is the status of these?

* [#3742] - Limits python version to <3.14



**Refactoring Project**
* I have merged the Quantities work from the refactoring project into the main branch of sasdata [sasdata #167](https://github.com/SasView/sasdata/pull/167)
* I will work on other branches this week, likely focussing on trends, operations on datasets, and loading and saving data.
* The refactoring roadmap is available [here](https://github.com/SasView/sasdata/blob/refactor_24/sasdata/refactor_roadmap.rst)
* Plotting refactor [branch](https://github.com/SasView/sasview/tree/plotting_refactor_tabs) has been rebased, are we able to review and merge?
   * We will consider this further at the contributor camp

**CodeScene and Ruff**
* Ruff is setup on SasView, SasData and SasModels. Codescene is only enabled for SasData.
  * Decision: Punt on hooking up codescence to sasmodels and sasview till after the camp. YES.
    * The original agreement was to activate CodeScene at the lowest level for sasmodels and sasview, as it has been for sasdata, once 6.1.1 was released.
* I have found codescene quite inflexible when working on merging the refactoring project into main - we should review the requirements at a later date, and before applying codescene to the other repositories.
  * Unlike ruff which will automatically change things on the CI, codescene demands unspecific changes and fails the CI.
  * Agreement that codescene is a useful developer tool, but we do not want to present a barrier to an everyday developer
  * We may be able to resolve problems through adjusting settings.

**Contributor Camp [Planning](https://github.com/SasView/sasview/wiki/ContributorCampXIV)**
* Update from Nov 3rd BIOSAS meeting: https://github.com/SasView/sasview/wiki/BioSAS-meetings (Wojtek)

**Help Desk Staffing needs**
* Dirk is primary and Steve is secondary for November.
* We have holes in the schedule from December onwards. Anybody willing and able?

**AOB?**
