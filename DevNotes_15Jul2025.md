**General updates**
* Next contributor camp planning - any updates?
* Hybrid SasView Tutorial (Tentative Oct 6-7) with Munich
* Technical group still meeting but every other week on alternate weeks to regular developer meeting

**Questions from Help desk**
  * Any new issues needing broader discussion?

**Status updates of ongoing projects**
* Refactoring Project (James/Lucas/Adam/Jeff)

**release work**
* 6.1.0 came out just before ICNS (congratulations all!!)
* 6.1.1 release (James)
  * code freeze target: mid-August
  * Final release: end of August. This coincides with the end of James' contract.

**Discussions items**
  * providing independent DOI's for every individual sasview products (sasmodels, sasdata, sascalc? etc?)
    * There is a proposal on the table to do this ([sasmodels issue #650](https://github.com/SasView/sasmodels/issues/650))
      * Discussion of benefits, costs and contraindications
  * providing DOI for betas and rc
    * The argument at last meeting was to not do so. Further thoughts since then? (benefits, costs and contraindications)
  * Ordering  on the author list.
    * Currently it is alphabetical. However this is not spelled out in the agreed policy (https://github.com/SasView/sasview/wiki/contribution_acknowledgments) and is further violated in the recommended citation
      * Jeff's proposal:
        * The release manager's name is first
        * This is followed by everyone who has made a contribution to **this particular release** (in alphabetical order)
        * A contribution is defined as either making a commit to any of the SasView repositories, or other significant contributions e.g. leading meetings, reviewing PRs, extensive testing
        * Followed finally by contributors who have made a contribution in any prior release (again in alphabetical order)
      * Discussion: benefits, costs and contraindications

**CI automation**
* There are many tasks that need to be done manually now, but could be automated
* Discussion: https://github.com/orgs/SasView/discussions/3475

** Code Quality
* Reminder: [Current Rules](https://github.com/SasView/sasview/wiki/DevNotes_DevGuide_CodingRules)*
  * Ruff, and codescene
* Codescene was disabled before the release.
* Are we ready to re-enable it?
* If so, at which level?
* At what level are we ready to integrate Ruff
  * Pre-commit hooks for Ruff formatting?
  * Ruff checks on PR?

**PRs**
  * https://github.com/SasView/sasview/labels/Discuss%20At%20The%20Call
  * https://github.com/SasView/sasmodels/labels/Discuss%20At%20The%20Call
  * https://github.com/SasView/sasdata/labels/Discuss%20At%20The%20Call
  * Any others?

**AOB?**
