* Discussion
  * Logging system: what to force console pop up for. Only errors (current) or also warnings?
    * Agreed to drop level needed to pop up console to warning
  * What Names need to be added to the contributors list? the collaborators list?
    * Create issue to add names
  * Do we need a new splash screen for 6.0? Is anyone willing and able do to it? and do we keep logos? do we need to add some if so?
    * Lucas will work on it
* Status updates on projects?
  * Plot refactoring project
    * Start weekly update meeting
  * GSC fast Debye calculator (debye efficiency) https://github.com/SasView/sasview/pull/2731
    * Windows and Ubuntu are now supported in 6.0
    * Mac is still an issue. It works in developer environments but not yet reliably in the installer so 6.0 will be using old method for mac
    * Should we close https://github.com/SasView/sasview/pull/2731? which is the same thing against main I think?
      * YES
    * Next steps?
      * Need to get Kristian access to a mac
  * Materials (pore size distribution and 3 phase invariant) ( https://github.com/SasView/sasview/issues?q=is%3Aissue+is%3Aopen+pore)
  * mumag https://github.com/SasView/sasview/pull/2825?
* Release 6.0.0 now in code freeze. Full release for summer
  * No new PR against 6.0.0 except
    * documentation - actually several new features probably still need documentation?
    * Fixes to bugs introduced in 6.0.0
  * We need to finalize approval for ~ two more PR https://github.com/SasView/sasview/wiki/v6.0.0
  * We need final cleanup for beta asap
    * Update ALL locations containing year and version?
    * A prelim list of what's changed
    * Other?
  * Need to test - any new bugs caught should be priority for fixing
* AOB