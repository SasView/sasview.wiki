**News**
* one more fortnightly before the end of year. Skip Dec 31
* Next meeting Dec 17 then Jan 14

**Status updates of ongoing projects**
* ORNL upcoming student projects - Any updates? (Marie or Jeff)
* Sasdata and Wayland Flatpack (James)
  * Need to choose maintainers for https://github.com/flathub/org.sasview.sasview
    * Start Jeff, Piotr, Wojciech, Butler, Miguel,Marie -- James to add 
* Shape2SAS Integration (Thomas)
* [Pore size distribution and 3 phase invariant](https://github.com/orgs/SasView/projects/12) (Paul)
* Including the full ausaxs including hydration layer, excluded volume, etc ...? (Kristian)

**Lund/SciLifeLab/LINXS workshop**
  * Save the date! Jan 7-10 2025
  * Registration
    * Ollie from ESS
    * Paul from NIST
    * Thomas from Denmark
    * Student from Chalmers, and one from Copenhagen

  * Expected
    * Piotr from ESS
    * from ISIS James, Greg and Lucas
    * Expecting several students (5-7?) from Lund Uni (Nylander and Edler)
    * Expecting 2-3 students from Hanna Barriga's group (Karolinska Institute)
  * Trying to engage MAX4 more
  * Think about "good first issues"
  * Registration: https://indico.linxs.lu.se/event/526/

**Help Mailing list needs help - discussion**
* BACKGROUND
  * On average we get one new help request every 10 day - but some require quite a few follow ups
  * Steve retires in 2 weeks
  * Regardless we should spread the load better to be sustainable
* DISCUSSION
  * any other thoughts besides rotation proposal 2 weeks ago?
  * For rotation proposal
    * What should the rotation frequency be? (weekly may be too much given above. Fortnightly? Once a month?
      * Monthly but with a primary and backup. Backup becomes primary the following month.
      * Steve/Paul = Dec, Paul/Jeff=Jan, Jeff/Miguel= Feb, Miguel/xx = March
      * Steve to put guidance on a wiki page
    * How to select rotators? Make table on wikipages (basically a spreadsheet)? Other ideas?
    * Archiving - currently private in mailman … making FAQ if appropriate
      * leave as is for now

**PRs Focus on** 
* Numpy and scipy
  * https://github.com/SasView/sasview/pull/3141
  * https://github.com/SasView/sasdata/pull/103
* 6.0.1 https://github.com/SasView/sasview/pulls?q=is%3Apr+is%3Aopen+label%3A%22SasView+6.0.1%22
* Merging release back to main https://github.com/SasView/sasview/pull/3133
* sasdata long-standing?
  * https://github.com/SasView/sasmodels/pull/608
  * https://github.com/SasView/sasmodels/pull/449
  * https://github.com/SasView/sasmodels/pull/570
  * https://github.com/SasView/sasmodels/pull/590

**QUESTION about 6.1 vs 6.2 and/or 7.0** 
* Immediate 6.1 .. by June? https://github.com/SasView/sasview/pulls?q=is%3Apr+is%3Aopen+label%3A%22SasView+6.1.0%22
  * Mumag before ICNS?
    * reader is clunky will want to replace with the NXcanSAS reader and/or the sasdata metadata input tool
    * Must have SOME documentation
  * 2D P(R) before ICNS?... and asap
  * Plugging model editors asap
  * Other things?  
* Longer term Question:
  * What is a reasonable release pace
  * Why do we seem to always have issues (and the more changes the more serious and lengthy the process)
  * How can we achieve the pace without causing problems given our resources. - can we use copilot? Other test infrastructure.

**Any other thoughts**
* Any other thoughts on the next contributor camp?
* AOB?
  * PK and BM have been working on getting a tinycc version that can ship with Mac and Linux distributions - Jeff to test with SasView this afternoon

