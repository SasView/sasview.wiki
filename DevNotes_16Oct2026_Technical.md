**Presentations**

Demo of Free-Form SAS work by Yugal Khanal (STFC)

**To Discuss**
* Refactor Hackathon Review
  * PRs that need review:
    * Attach/Detach Windows: https://github.com/SasView/sasview/pull/4144 - now accepted, ready for merge?
    * MuMag + Trends: https://github.com/SasView/sasview/pull/4133 - under review
       * Does this need a second review, or is it ready?
    * Plotting Refactor Integration: https://github.com/SasView/sasview/pull/4151 - review requested
  * WIP:
     * Project Board: https://github.com/orgs/SasView/projects/30
  * Adam Washington is working on SasData refactored reader issues next week. The previous PRs have now been merged.
  * Next Hackathon - Early December - [Doodle poll](https://doodle.com/group-poll/participate/e33lj39e)
* Planning for Contributor Camp
  * James to present the current status of the refactor project(?). Would need to be Nov. 3 or 4 (or 6/7/8 am-ish PST on a later day).
  * Expected projects to be worked on
    * Refactoring Data/Magnetism/SAND/Plotting: Paul S., Jeff, Dirk, Annika, Jonathon (remote?), James (remote), Paul N.(Attending? - Probably not)
    * Sasmodels refactor/rework: Paul B., Paul K., Jan Skov (Attending?), Sarah(?), Marianne(?)
    * Automating Releases and CI Improvements: Anyone to work on them?
    * Bug Fixes, maintenance, etc. (tragedy of the commons)

**Next bug fix release**
* 6.2.1
  * Release date: Before contributor camp - aiming for 23rd October
  * Release Candidate 1 came out on 12th October
  * I intend to create and send out Release Candidate 2 on the 16th October
    * This was necessitated by discovery of a bug in the CI, which showed that versions of dependencies were not being updated due to cached environments being used instead.
    * Is our approach to release branches the right one? For this release, we created a branch from the v6.2.0 tag, and therefore used those pinned dependencies throughout the development/release cycle.
  * We also found that the CI failed for the first Release Candidate due to the subscription for the Windows signing expiring on 8th October.
    * This means that there are no installers for Release Candidate 1.
    * PR [#4161](https://github.com/SasView/sasview/pull/4161) has addressed this by temporarily disabling Windows signing.
    * Any further updates?
    * When do other signing certificates expire?
  * Please test this and give feedback!

**ADRs and other Discussion**
  * Discussions to bring up:
    * [Context files in repo discussion](https://github.com/orgs/SasView/discussions/4069)

**AOB?**
