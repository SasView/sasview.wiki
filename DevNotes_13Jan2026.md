**General Updates**
* Wojtek setting up a working group to redesign the generic scattering calculator - Jan 29 meeting - Wojciech
* Refactoring project quarterly hackathons - Jeff.
* Neutron GRC in Bilbao in April - Yun
* Technical meeting report - Jeff?
* Major Project updates
  * Refactoring Project: The roadmap is available [here](https://github.com/SasView/sasdata/blob/refactor_24/sasdata/refactor_roadmap.rst).
* Any students/interns/seasonal employees in the works?

**Next Contributor Camp** 10 min max discussion then table till next meeting

In order to have a camp in 2026, history suggests we need to start planning now.
* Prague and Paris (Soleil or LPS in Orsay) have been discussed
* Are there other venues thoughts?
* Other thoughts

**Releases**
* 6.1.2 is now out
* 6.1.3 release envisaged for first quarter:
  * 6.1.3 branch created off of 6.1.2 release point.
  * [Status](https://github.com/SasView/sasview/wiki/v6.1.3)
  * Any urgent things missed?

**Open Pull Requests**

* sasview - 3 approved (1 with conflicts), 8 ready for review, 10 in draft
  * Approved - Ready to merge?
    * [#3837](https://github.com/SasView/sasview/pull/3837) - Sets 'Stack Plots' for slicers as a global user preference
    * [#3834](https://github.com/SasView/sasview/pull/3834) - Bump dawidd6/action-download-artifact from 11 to 12
    * [#3829](https://github.com/SasView/sasview/pull/3829) - Final 6.1.2 work to merge into main
    * [#3810](https://github.com/SasView/sasview/pull/3810) - 3796: Fix name selection issue in Data Operations Panel. `Does it need a functionality review?`
  * Approved - ⚠️ Has conflicts
    * [#3534](https://github.com/SasView/sasview/pull/3534) - Fetching of the license file from relative path (1 approval, HAS MERGE CONFLICTS). `Can we delete this PR as no longer needed? `
  * Needs review
    * [#3835](https://github.com/SasView/sasview/pull/3835) - Adds uncertainties to Invariant inputs. `Needs a reviewer`
    * [#3833](https://github.com/SasView/sasview/pull/3833) - Generalize Corfunc Slider
    * [#3832](https://github.com/SasView/sasview/pull/3832) - Support angularly replicated 'symmetric' slicers
    * [#3790](https://github.com/SasView/sasview/pull/3790) - 2091 slider option for parameters
    * [#3786](https://github.com/SasView/sasview/pull/3786) - Support for SAXS fitting (v2). `have the comments been addressed? do we still need a functionality review?`
    * [#3602](https://github.com/SasView/sasview/pull/3602) - Dependabot:  Include all action updates in one PR `getting long in the tooth - what to do?`
  * In draft
    * [#3781](https://github.com/SasView/sasview/pull/3781) - Python fq test
    * [#3777](https://github.com/SasView/sasview/pull/3777) - Implement event mediator
    * [#3761](https://github.com/SasView/sasview/pull/3761) - Keep the tabbed plot widget inside the main window
    * [#3456](https://github.com/SasView/sasview/pull/3456) - Test pdf viewing
    * [#3148](https://github.com/SasView/sasview/pull/3148) - Set proper plot scales for ancillary plots
    * [#3111](https://github.com/SasView/sasview/pull/3111) - Plotting refactor integration
    * [#3006](https://github.com/SasView/sasview/pull/3006) - Refactoring Branch
    * [#2940](https://github.com/SasView/sasview/pull/2940) - Plotting refactor
    * [#2782](https://github.com/SasView/sasview/pull/2782) - Interpolation for operations
    * [#2315](https://github.com/SasView/sasview/pull/2315) - Sending data to fitting automatically plots the data (#2299)

* SasData - 5 drafts, 1 in question

  * [#47](https://github.com/SasView/sasdata/pull/47) - manipulations.py rewrite - Keep open?

* SasModels - 11 ready for review, 2 competing (#608 and #658), 3 drafts

  * Approved - Ready to merge?
    * [#689](https://github.com/SasView/sasmodels/pull/689) - Model for a mixture of two homopolymers (case 0 in rpa model)
    * [#677](https://github.com/SasView/sasmodels/pull/677) - Fix RepeatedKernelRetrieval error in OpenCL
    * [#667](https://github.com/SasView/sasmodels/pull/667) - Adjust limits for Guinier-Porod model
  * Needs review
    * [#693](https://github.com/SasView/sasmodels/pull/693) - Final 1.0.12 release

    * [#676](https://github.com/SasView/sasmodels/pull/676) - Update examples and plotters for bumps webview
    * [#673](https://github.com/SasView/sasmodels/pull/673) - Fix limits on angles and angular dispersity
    * [#671](https://github.com/SasView/sasmodels/pull/671) - Update orientation viewer
    * [#665](https://github.com/SasView/sasmodels/pull/665) - Send data mask from theory calculator into plotter
    * [#658](https://github.com/SasView/sasmodels/pull/658) - Simple adaptive integration
    * [#651](https://github.com/SasView/sasmodels/pull/651) - Allow sasmodels. compare to use bumps webview instead of wx
    * [#608](https://github.com/SasView/sasmodels/pull/608) - Better integration
    * [#570](https://github.com/SasView/sasmodels/pull/570) - Allow pure python Fq for beta approximation
    * [#507](https://github.com/SasView/sasmodels/pull/507) - paracrystalline model simulation
  * In draft
    * [#536](https://github.com/SasView/sasmodels/pull/536) - Oriented sesans transform
    * [#533](https://github.com/SasView/sasmodels/pull/533) - fixed switched nomenclature for length and width
    * [#449](https://github.com/SasView/sasmodels/pull/449) - WIP: Spelling fixes in two_power_law model

**ADRs**
  * Sent to the mailing list
    * https://github.com/orgs/SasView/discussions/3245: Dependency Freezing
      * Jeff to write final version and include info on freezing between versions (no changes between bug fixes, small changes for feature revisions, and open for major changes, unless issues found with specific dependency versions), and remove pins when merging release branch into main
    * https://github.com/orgs/SasView/discussions/3170: Type hints - new suggestion to not require them, but PR reviewers should note they are missing, with a suggestion on implementation - Finalize?
    * https://github.com/orgs/SasView/discussions/3583: Revised ADR Process - Finalize?
  * Ongoing discussion:
    * https://github.com/orgs/SasView/discussions/3171: Linter
      * Linter would only apply to ruff - send out for review?
      * Codescene work will be separate
    * https://github.com/orgs/SasView/discussions/3503: Citing SasView and Parallel Projects
      * Suggestion from technical meeting on Dec. 12: Generate DOIs for parallel packages (sasmodels and sasdata), have them all under the same Zenodo community ([SasView](https://zenodo.org/communities/sasview-analysis/records?q=&l=list&p=1&s=10&sort=newest)), only have users cite parallel packages if used for scripting (GUI use - cite SasView only)

**Help Desk Staffing**
* We need volunteers. Anybody willing and able?

**AOB?**
