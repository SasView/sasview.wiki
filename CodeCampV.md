SasView Code Camp V
===================

Introduction
------------

The fifth SasView Code Camp was held at the [​Spallation Neutron Source](http://neutrons.ornl.gov) , Oak Ridge, Tennessee from 4th to 11th October, 2016

Local arrangements were made by Mathieu Doucet with details on the [planning page](CodeCampV_Planning) .

Initial Goals
-------------

The management team met on Monday afternoon just prior to the Code Camp to work on a proposed set of goals for the Camp based on the [​published roadmap](https://github.com/SasView/documents/blob/master/SasView%20Roadmap%202015-11-24.md) but informed by the many developments and activities that have taken place since the last official update. For example the ESS contribution through its SINE2020 funding to work on refactoring the GUI, an activity targeted for 2019 in the roadmap, makes moot some of the smaller GUI enhancements envisaged earlier. Further, the final release of SasView version 4.0, completing the work from the [previous Code Camp in Delft](CodeCampIV) , was released just prior to the code camp. The plan was presented to the developers and after a brief disscussion the primary goals for the code camp, which will be translated to the next update to the [​roadmap](https://github.com/SasView/documents/blob/master/SasView%20Roadmap.md) , were agreed:

-   TBA from list of tickets

<!-- -->

-   Add a new corfunc perspective

<!-- -->

-   Added file converter to support multifile data

<!-- -->

-   Integrate SESANS into the SasView GUI

<!-- -->

-   Fix Save Project when constrained fits are used

<!-- -->

-   Continue work on GUI refactoring (and the clean separation of UI from computational code).

<!-- -->

-   Work on increasing model coverage looking at non-overlap with SASfit models.

<!-- -->

-   Begin work refactoring/clean-up of Batch fitting (to include batch operations on roi such as box sum and slices).

<!-- -->

-   Finish model documentation review and formatting

<!-- -->

-   Add missing documentation and documentation of new functionality

<!-- -->

-   Work on improving infrastructure (build systems, 64 bit/Anaconda on all platforms of build machines, trac, licensing, etc)

These tasks build on the work done for release 4.0 and are aimed at a 4.1 release in late 2016/early 2017. The major items for this release are the integration of SESANS analysis, improvements to the Save Project functionality, inclusion of some models from SasFit, enhanced documentation and improved reliability.

Participants
------------

|                            |                             |                     |                        |
|----------------------------|-----------------------------|---------------------|------------------------|
| Mathieu Doucet (ORNL)      | Andrew Jackson (ESS)        | Paul Butler (NIST)  | Steve King (STFC)      |
| Ricardo Ferraz Leal (ORNL) | Piotr Rozyczko (ESS)        | Jeff Krzywon (NIST) | Richard Heenan (STFC)  |
| Wim Bouwman (Delft)        | Wojciech Potrzebowski (ESS) | Dirk Honecker (ILL) | David Mannicke (ANSTO) |
| Jurrian Bakker (Delft)     |                             |                     |                        |

Progress and Outcomes
---------------------

This code camp brought 13 developers together to work for 7 days on the [​SasView](http://github.com/sasview/sasview) and [​sasmodels](http://github.com/sasview/sasmodels) code, documentation, and development infrastructure. One new developer, Dirk Honecker from ILL, joined the project.

As usual the camp began with introductions and updates from all the partner labs. NIST indicated that SasView usage has grown significantly among its users and staff, a trend that should only continue with the new features available in release of 4.0. This collaborative community approach to analysis software development is key to NIST’s ability to provide maximum data analysis support for the long term and the hope is to expand the number of staff able to contribute beyond the current 3 developers as time goes on. ANSTO have been focused on delivering data reduction for two new beam lines - Kookaburra and Bilby - but they want to be able to support their users who analyse their data using SasView. ISIS were happy to report that they had somehow managed to hire a summer undergrad to work on the code this summer who was extraordinarily productive providing many fixes and new features to the project. Several people asked about the possibility of hiring him again and it was suggested that was not out of the realm of possibility. From the ILL, Dirk Honecker introduced himself and said that his primary interest was in getting magnetic and oriented models working properly. SNS has users who use SasView and the primary interest from the facility is in incorporating sasmodels into their web-based data work flow, requiring some work on the sasmodels API. Delft has done some work on the SESANS project but not progressed as much as it would have liked on the code since last code camp. Their hope is that they can get an initial access to modelling SESANS data from within the SasView GUI at this code camp. Finally, ESS have continued the work laid out in the SINE2020 project - the first new specific funding for SasView since the UTK NSF grant ended mid 2012 - focusing on GUI redesign for SasView, SasFit integration work and performance enhancement of sasmodels.

While not slated for deployment in the next release, the work on GUI refactoring and SASfit model integration, tasks receiving the attention of the full time SasView developers at ESS, continued at this code camp in preparation for release 5.0. As part of that effort, some review discussions were undertaken and a few other developers began to help with those tasks both to speed up the development to meet our target release but more importantly to start learning the new code base for a smooth transition as the time approaches.

To focus the work for the code camp, the management team made proposed we target late 2016 for a v4.1 release of the features discussed and agreed. In order to achieve this, the development team was placed in [groups?](CodeCampVWorkingGroups) focusing on:

-   New GUI
-   SESANS analysis integration
-   Sasmodels bug fixing and enhancement
-   SasView bug fixing and enhancement
-   Documentation & Training
-   Developer Infrastructure

By the end of the code camp, most of the main goals had been achieved. SESANS functionality was working in the GUI - both transforming SANS models automatically and calculating SESANS function directly. The save project functionality had been improved and repaired. The models from SASFit that do not currently overlap with sasmodels had been identified and work started on shipping them to the sasmodels marketplace for users to download. Refactoring of oriented cylinder-type models had begun to improve the behaviour when using orientation distributions. The documentation was broadly reviewed, then corrected and significantly expanded and enhanced to keep pace with the large number of new features and improved existing ones. As can be seen from the list of tickets that were closed or worked on during the code camp, there was a lot of work on stability improvements and bug fixing.

The work that had been done by Lewis O'Driscoll at ISIS over the summer was integrated into the main code base, adding a Correlation Function perspective, and a data converter for file formats that put Q and I in separate files. Perhaps the most exciting addition however is the sasmodels [​marketplace](http://http://marketplace.sasview.org) that Lewis wrote which is now live and has the potential of changing the way new models are developed and shared.

At the same time, several infrastructure enhancements needed to support the efficient development and deployment of SasView were made: some of the build servers were upgraded to deploy with scipy 0.18 (which proved to be more difficult than anticipated); a test build server for a 64bit windows build was set up and it was agreed that 4.1 will be the last 32bit Windows release; the Trac server was properly integrated with Github so that code browsing works and commit messages can add comments to and close Trac tickets. The developers all became comfortable with a branch-work-merge/pull request workflow, rather than committing all changes to master. This approach will hopefully allow us to make more frequent releases as we can choose to not include code in master that is not yet stable enough.

Overall, very good progress was made towards the 4.1 release goals.

### Code Stats

Over the camp 81 tickets were closed.

Over the period of the camp, ten developers contributed to the [​!SasView code repository](http://github.com/sasview/sasview) . There were 113 commits to all branches and master had 344 files changed with 79,668 additions and 39,499 deletions.

There were contributions from 10 developers to the [​sasmodels code repository](http://github.com/sasview/sasmodels) . There were 52 commits to all branches and master had 1 pull request and a total of 46 commits. 57 files changed with 1,462 additions and 550 deletions.

Next Steps
----------

All the developers will continue to work on the tickets that are assigned to them. The aim is for anything that is going to make it into 4.1 to be ready for merging with master by the end of October or mid-November at latest. It is interesting to not the ever increasing productivity and efficiency of the code camps, an indication of the growth and maturation of the development community.

Photos
------

[​All photos from the code camp are here](https://photos.app.goo.gl/mQ6u1fiCUxoso5TCA)

[![](https://c2.staticflickr.com/6/5751/30181537281_e0590738ec_n.jpg)](https://c2.staticflickr.com/6/5751/30181537281_e0590738ec_n.jpg) [![](https://c5.staticflickr.com/9/8419/30232050876_82ae34ae08_n.jpg)](https://c5.staticflickr.com/9/8419/30232050876_82ae34ae08_n.jpg) [![](https://c8.staticflickr.com/9/8560/30267014415_7605539c24_n.jpg)](https://c8.staticflickr.com/9/8560/30267014415_7605539c24_n.jpg)

Ticket Summary
--------------

### Tickets Closed

Milestone: SansView 2.1.1 (1 match)
-----------------------------------

<table>
<colgroup>
<col width="20%" />
<col width="20%" />
<col width="20%" />
<col width="20%" />
<col width="20%" />
</colgroup>
<thead>
<tr class="header">
<th><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></th>
<th><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></th>
<th><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></th>
<th><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></th>
<th><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><a href="/SasView/sasview/issues/298">SasView/sasview#298</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/298">Hayter Penfold model gives incorrect result</a></td>
<td></td>
<td>butlerpd</td>
</tr>
<tr class="even">
<td><h2 id="milestone-sasview-4.0.0-10-matches">Milestone: SasView 4.0.0 (10 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/755">SasView/sasview#755</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/755">Data Info should display shape of 2D data</a></td>
<td></td>
<td>lewis</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/754">SasView/sasview#754</a></td>
<td>obsolete</td>
<td><a href="/SasView/sasview/issues/754">Data2D stores no information about the shape/dimensionality of the data</a></td>
<td></td>
<td>lewis</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/747">SasView/sasview#747</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/747">loading invariant analysis doesn't</a></td>
<td></td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/717">SasView/sasview#717</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/717">Need to develop &quot;marketplace&quot; for new models</a></td>
<td>lewis</td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/581">SasView/sasview#581</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/581">Saving plot as Raw RGBA format generates an image-less file</a></td>
<td>smk78</td>
<td>smk78</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/579">SasView/sasview#579</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/579">Re-position of Add Text in a plot panel is not possible</a></td>
<td>lewis</td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/503">SasView/sasview#503</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/503">clean up ImageViewer interface</a></td>
<td>butler</td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/428">SasView/sasview#428</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/428">Add polymer micelle model</a></td>
<td></td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/407">SasView/sasview#407</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/407">Unselect all data does not include sub-datasets</a></td>
<td>lewis</td>
<td>ajj</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/393">SasView/sasview#393</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/393">Allow user to set plot range</a></td>
<td>lewis</td>
<td>mathieu</td>
</tr>
<tr class="even">
<td><h2 id="milestone-sasview-4.1.0-64-matches">Milestone: SasView 4.1.0 (64 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/871">SasView/sasview#871</a></td>
<td>duplicate</td>
<td><a href="/SasView/sasview/issues/871">S(q) models should not have scale and background parameters added</a></td>
<td>ajj</td>
<td>ajj</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/868">SasView/sasview#868</a></td>
<td>duplicate</td>
<td><a href="/SasView/sasview/issues/868">&quot;compute&quot; button still not working</a></td>
<td></td>
<td>richardh</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/867">SasView/sasview#867</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/867">load_models now ignores old sasview 3 custom models</a></td>
<td>mathieu</td>
<td>richardh</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/865">SasView/sasview#865</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/865">Also allow the Python Shell/Editor to be invoked from the Fitting &gt; Edit Custom Models sub-menu</a></td>
<td>smk78</td>
<td>richardh</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/864">SasView/sasview#864</a></td>
<td>duplicate</td>
<td><a href="/SasView/sasview/issues/864">plug-in model unit tests from python shell not always working?</a></td>
<td>pkienzle</td>
<td>richardh</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/860">SasView/sasview#860</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/860">Old-style custom models don't load</a></td>
<td></td>
<td>wojciech</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/855">SasView/sasview#855</a></td>
<td>duplicate</td>
<td><a href="/SasView/sasview/issues/855">Load project issues</a></td>
<td>krzywon</td>
<td>richardh</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/853">SasView/sasview#853</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/853">Fix Report Results</a></td>
<td>krzywon</td>
<td>smk78</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/852">SasView/sasview#852</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/852">Review new File Converter documentation</a></td>
<td>smk78</td>
<td>smk78</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/850">SasView/sasview#850</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/850">Review new GPU and OpenCL documentation</a></td>
<td>smk78</td>
<td>smk78</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/849">SasView/sasview#849</a></td>
<td>wontfix</td>
<td><a href="/SasView/sasview/issues/849">Check orientational distribution</a></td>
<td>dirk</td>
<td>dirk</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/848">SasView/sasview#848</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/848">Let a custom model class name differ from its model name</a></td>
<td>mathieu</td>
<td>mathieu</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/846">SasView/sasview#846</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/846">Theories not deleted when before loading project file</a></td>
<td>krzywon</td>
<td>krzywon</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/843">SasView/sasview#843</a></td>
<td>invalid</td>
<td><a href="/SasView/sasview/issues/843">Fitting Range and Checked Fit Parameters Not Saved</a></td>
<td></td>
<td>krzywon</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/842">SasView/sasview#842</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/842">Incorporate instructions for running the SESANS GUI</a></td>
<td>smk78</td>
<td>smk78</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/840">SasView/sasview#840</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/840">Magentism crashes SasView on Mac</a></td>
<td>wojciech</td>
<td>wojciech</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/837">SasView/sasview#837</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/837">cannot set custom smearing without data</a></td>
<td>mathieu</td>
<td>pkienzle</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/836">SasView/sasview#836</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/836">Clean up test data folder</a></td>
<td>smk78</td>
<td>smk78</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/834">SasView/sasview#834</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/834">Update the test data documentation</a></td>
<td>smk78</td>
<td>smk78</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/833">SasView/sasview#833</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/833">Update data_formats.rst when File Converter branch merged</a></td>
<td>smk78</td>
<td>smk78</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/832">SasView/sasview#832</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/832">testing custom models - issues?</a></td>
<td>pkienzle</td>
<td>richardh</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/831">SasView/sasview#831</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/831">No about menu item on Mac</a></td>
<td>ajj</td>
<td>ajj</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasmodels/issues/110">SasView/sasmodels#110</a></td>
<td>fixed</td>
<td><a href="/SasView/sasmodels/issues/110">Add documentation on Hankel transformation for SESANS</a></td>
<td>wimbouwman</td>
<td>wimbouwman</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/830">SasView/sasview#830</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/830">Make the Python Shell Check Model error/info popup window bigger</a></td>
<td>piotr</td>
<td>smk78</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/829">SasView/sasview#829</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/829">Update documentation of data formats to Include SESANS</a></td>
<td>wimbouwman</td>
<td>wimbouwman</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/828">SasView/sasview#828</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/828">Add ANSTO logo to website footer</a></td>
<td>smk78</td>
<td>smk78</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/826">SasView/sasview#826</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/826">Remove Select All parameters checkbox from FitPage</a></td>
<td>mathieu</td>
<td>smk78</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/825">SasView/sasview#825</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/825">Change default for parameter selection boxes on FitPage</a></td>
<td>mathieu</td>
<td>smk78</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/824">SasView/sasview#824</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/824">Investigate core shell bicelle model</a></td>
<td>butler</td>
<td>richardh</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/823">SasView/sasview#823</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/823">Compute button does nothing when there is data in the fit page</a></td>
<td>ajj</td>
<td>ajj</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/822">SasView/sasview#822</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/822">Update Acknowledgement window</a></td>
<td>smk78</td>
<td>smk78</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/821">SasView/sasview#821</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/821">Update About window</a></td>
<td>smk78</td>
<td>smk78</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/819">SasView/sasview#819</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/819">Update acknowledgement text in local_config.py when corfunc branch is merged</a></td>
<td>smk78</td>
<td>smk78</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/818">SasView/sasview#818</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/818">Generate Zenodo DOI's for 4.0-beta and 4.0 release</a></td>
<td></td>
<td>smk78</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/816">SasView/sasview#816</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/816">Rescale smeared to unsmeared model</a></td>
<td>mathieu</td>
<td>mathieu</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/814">SasView/sasview#814</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/814">Merge file converter branch</a></td>
<td>ajj</td>
<td>smk78</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/813">SasView/sasview#813</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/813">Merge corfunc branch</a></td>
<td>ajj</td>
<td>smk78</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/812">SasView/sasview#812</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/812">copy paste parameters should also copy constraints</a></td>
<td>piotr</td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/809">SasView/sasview#809</a></td>
<td>wontfix</td>
<td><a href="/SasView/sasview/issues/809">Hard crash when running complex model on GPU</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/806">SasView/sasview#806</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/806">Reparameterize hollow_cylinder</a></td>
<td>richardh</td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/805">SasView/sasview#805</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/805">custom model name and id must be the same</a></td>
<td>mathieu</td>
<td>pkienzle</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/804">SasView/sasview#804</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/804">custom models override builtin models of the same name</a></td>
<td>mathieu</td>
<td>pkienzle</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/797">SasView/sasview#797</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/797">OpenCL errors on exit</a></td>
<td>wojciech</td>
<td>pkienzle</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/795">SasView/sasview#795</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/795">custom models not appearing with structure factor button</a></td>
<td>mathieu</td>
<td>pkienzle</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/793">SasView/sasview#793</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/793">Allow editing of C models from SasView GUI tools</a></td>
<td>piotr</td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/787">SasView/sasview#787</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/787">Add link to model marketplace in SasView</a></td>
<td>mathieu</td>
<td>lewis</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/783">SasView/sasview#783</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/783">Logging is broken when &quot;error while determining build number&quot; is emitted</a></td>
<td>wojciech</td>
<td>smk78</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/770">SasView/sasview#770</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/770">Instrumental smearing not set automatically based on data</a></td>
<td>mathieu</td>
<td>ajj</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/769">SasView/sasview#769</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/769">Add timestamp to console log entries</a></td>
<td>piotr</td>
<td>ajj</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/761">SasView/sasview#761</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/761">Save Analysis option greyed out</a></td>
<td>piotr</td>
<td>lewis</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/756">SasView/sasview#756</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/756">custom models reloaded too often</a></td>
<td>wojciech</td>
<td>pkienzle</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/748">SasView/sasview#748</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/748">Problem with Generic Scattering Calculator buttons</a></td>
<td>butler</td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/713">SasView/sasview#713</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/713">min value on flat background should not be zero but -inf</a></td>
<td>richardh</td>
<td>richardh</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/708">SasView/sasview#708</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/708">updated custom models not being recompiled</a></td>
<td>wojciech</td>
<td>pkienzle</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/685">SasView/sasview#685</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/685">be_polyelectrolyte model docs</a></td>
<td>richardh</td>
<td>richardh</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/668">SasView/sasview#668</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/668">Change category management to load from models rather than default json file</a></td>
<td>mathieu</td>
<td>ajj</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/645">SasView/sasview#645</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/645">Add Menu Help to User Documentation</a></td>
<td>smk78</td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/633">SasView/sasview#633</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/633">Support loading of data files from Anton Parr SAXSess</a></td>
<td>krzywon</td>
<td>ajj</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/626">SasView/sasview#626</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/626">Data Operations should allow for reasonable numerical fluctuations in q</a></td>
<td>mathieu</td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/553">SasView/sasview#553</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/553">Move GIT revision number to build script</a></td>
<td>wojciech</td>
<td>krzywon</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/549">SasView/sasview#549</a></td>
<td>duplicate</td>
<td><a href="/SasView/sasview/issues/549">Save Project and Save Analysis don't open on double clicking</a></td>
<td>krzywon</td>
<td>krzywon</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/425">SasView/sasview#425</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/425">Problem with multishell model - glitches at high Q</a></td>
<td>ajj</td>
<td>ajj</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/388">SasView/sasview#388</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/388">Fix License.txt</a></td>
<td>ajj</td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/239">SasView/sasview#239</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/239">Save Analysis doesn't work for combined models</a></td>
<td>jhjcho</td>
<td>ajjackson</td>
</tr>
<tr class="even">
<td><h2 id="milestone-admin-tasks-2-matches">Milestone: Admin Tasks (2 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/835">SasView/sasview#835</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/835">github integration not working on sasmodels</a></td>
<td>ajj</td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/827">SasView/sasview#827</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/827">Push new documentation to the website</a></td>
<td>ajj</td>
<td>smk78</td>
</tr>
<tr class="even">
<td><h2 id="milestone-sasview-next-release-1-4-matches">Milestone: SasView Next Release +1 (4 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?status=closed&amp;changetime=2016-10-03..2016-10-11&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/737">SasView/sasview#737</a></td>
<td>obsolete</td>
<td><a href="/SasView/sasview/issues/737">swollen sphere parameterization</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/636">SasView/sasview#636</a></td>
<td>wontfix</td>
<td><a href="/SasView/sasview/issues/636">Problems with Proxies OS X 10.9</a></td>
<td>ajj</td>
<td>John White</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/546">SasView/sasview#546</a></td>
<td>wontfix</td>
<td><a href="/SasView/sasview/issues/546">Do we use libxml2?</a></td>
<td></td>
<td>smk78</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/398">SasView/sasview#398</a></td>
<td>wontfix</td>
<td><a href="/SasView/sasview/issues/398">On Mac with WX 3.0 can kill fitting perspective and can't get it back</a></td>
<td>ajj</td>
<td>ajj</td>
</tr>
</tbody>
</table>
