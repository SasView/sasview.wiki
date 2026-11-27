* Led by Paul Sharp

**Contributor Camp Review**
* PRs that need review - **These PRs should be updated to incorporate the CI fixes done at the camp:**
  * [#4180](https://github.com/SasView/sasview/pull/4180) Add AI usage questions to the pull request template
    * Feedback very welcome here!
  * [#4205](https://github.com/SasView/sasview/pull/4205) parameter slider - alternative version (#2091)
    * Discussion between this and [#3790](https://github.com/SasView/sasview/pull/3790).
  * [#4206](https://github.com/SasView/sasview/pull/4206) Remove pluginmodel.py
    * Should be merged after update.
  * [#4207](https://github.com/SasView/sasview/pull/4207) 2735 polydisperse constraints in projects
  * [#4225](https://github.com/SasView/sasview/pull/4225) 4223 data operation tool
  * [#4233](https://github.com/SasView/sasview/pull/4233) refactored calculators so they all are plugin-like, based on a common baseclass
    * Still marked as draft.

* AI Discussion
  * Use of AI within SasView was discussed at length at the camp, any further thoughts?
  * Do we need an AI policy for SasView?
    * Can we take inspiration from the Mantid [AI policy](https://github.com/mantidproject/mantid/blob/main/AI_POLICY.md) and [AGENTS.md](https://github.com/mantidproject/mantid/blob/main/AGENTS.md)
    * How can a developer tell that code does not breach copyright?
    * Higher-quality LLMs do take account of licences for linking modules - e.g. Claude noticed a licence mismatch - maybe make this explicit ourselves.
    * Want to push this soon given the rise of AI in software.
    * Need to make sure PRs remain a sensible size, so high-quality reviews are possible - check existing SasView guidance.
    * Can we include existing developer guidance from the wiki?

* CI Discussion
  * A **very** lot of time was taken up both at the contributor camp and since in trying to fix our CI.
  * The CI was broken in the following ways:
    * Development dependencies for SasData and SasModels that support python 3.15 were not propagated through to the final build
    * Changes to SasModels broke tests in SasView, without a timely fix being applied 
      * (IMV, a **very** poorly designed test is the bigger issue here)
    * Incorporating the SasData refactoring project into SasView breaks the tests.
      * I am extremely keen that we do not xfail the test suite into oblivion. Hence, I think a halfway measure of supporting both data types is preferable (see for example [#4197](https://github.com/SasView/sasview/pull/4197))
    * Skipped/xfailed tests are not reviewed - I was able to re-enable some now passing tests.
    * The code to use pinned dependencies for release branches did not work properly.
  * It is still the case that wheels are built for SasData and SasModels that can are discarded if a particular version of either library is specified.
    * Do we still need to build the separate wheels?
  * We are rapidly approaching the point where we will need to invest considerable time in an extensive refactor of our CI. In particular, we should look to make use of Actions in the github marketplace to replace jobs we are doing manually.
  * Does anyone want to look at this?

**Version 6.2.1 Release**
* A new [release candidate](https://github.com/SasView/sasview/releases/tag/v6.2.1rc3) is now available
  * Note that installers will be added at a later date (hopefully next week).
* Please test and provide feedback!
* Release date: Early December
* Release Candidate 1 came out on 12th October
* Release Candidate 2 was tagged, but the release binaries had issues (led to a banned github account!)
  * There are no installers for Release Candidate 1 or 2.
* Signing Certificate renewed! Likely a one-off issue due to changes in purchasing. Future updates are likely to be seamless.
  * Secrets were updated in the repositories during the contributor camp, still need to verify they work properly.

**Refactor Hackathon IV**
  
* Scheduled for December 7th-9th
* Daily check ins at 9am EST, 2pm GMT, 3pm CEST
* Two big discussion topics:
  * How to better manage the increasingly unwieldy refactoring branches, particularly as work is now being added to both SasData and SasView, with both repos also receiving updates to their main branches.
  * Clarifying the role of the `SasData`, `SasMeasurement`, and `SasDerivedMeasurement` data objects, and how they will be implemented in both SasView and SasData.
* Intention is for Refactor Hackathon V to take place in February 2027.

**Vulnerability Checks**
* Review [NIST vulnerabilities list](https://nvd.nist.gov/vuln) and potential impacts on SasView.
  * Is there an RSS feed for this?

**AOB?**