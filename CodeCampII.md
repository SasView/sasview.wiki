SasView Code Camp-II
====================

*(Last edited: 06-Apr-2014)*

\

**Introduction**

Code Camp-II was held at the [​Rutherford Appleton Laboratory](http://www.stfc.ac.uk/2489.aspx) (RAL), UK, home to [​ISIS](http://www.isis.stfc.ac.uk/) & the [​Diamond Light Source](http://www.diamond.ac.uk/) . The Camp ran from the morning of Monday 31 March until lunchtime on Sunday 6 April 2014 with a 'meet-and-greet' over dinner on the evening of Sunday 30 March.

The local arrangements were kindly made by Steve King (ISIS) with details on the [planning page](CodeCampII_Proposal)

\

**Purpose of the Code Camp**

The high level objectives of the Code Camp were:

-   To learn about the SasView development environment
-   To progress and complete tickets in an encouraging and nurturing expert environment
-   To shape the future development of SasView

In addition, on the first day, a series of specific objectives were set:

-   Address admin issues (Such as build server configuration, ensuring the right people have access to UTK server etc)
-   Work on large key tasks (integration of bumps, restructuring of documentation, compatibility with wx 3.0, refactoring of C models)
-   Address all tickets needed for Release and have the code in a release build state.
-   Address tasks that participants have brought (requests from home institution and personal pet projects)
-   Address tickets on the wish list as time/skill/interest allow

\

**Participants**

-   Paul Butler (NIST)
-   Paul Kienzle (NIST)
-   Jeff Krzywon (NIST)
-   Mathieu Doucet (SNS)
-   Andrew Jackson (ESS)
-   Torben Nielsen (ESS)
-   Miguel Gonzalez (ILL)
-   Tobias Richter (DLS)
-   Richard Heenan (ISIS)
-   Steve King (ISIS)
-   Peter Parker (ISIS)

\

**Photos**

Photos from the code camp can be found at: [https://photos.app.goo.gl/wMsDfsGtqzcdbHBSA](https://photos.app.goo.gl/wMsDfsGtqzcdbHBSA)

\

**Progress/Outcomes**

There were over 100 commits to the SasView code repository, and over 50 tickets were addressed, created or updated during the week.

A survey of which versions of packages were being used was made (ticket [SasView/sasview\#362](/SasView/sasview/issues/362) ) is mostly complete but again is viewed as too risky to deploy for this release.

Aside from these, work covering a lot of ground was done during the code camp, including a new release of Refl1D. Much of this is documented to some extent in the commits made this week and in the tickets below.

Importantly, several new developers (Torben Nielsen (ESS), Tobias Richter (Diamond) and Richard Heenan (ISIS)) were introduced to the code and have begun to make contributions. The existing developers made good use of the week to make progress on existing tasks and to address new ones.

There was discussion of the direction that SasView should head in, with a presentation from Mathieu Doucet of his web-based data reduction using Mantid. He proposed a similar approach for SasView and it was agreed that he and Torben would work on some technology demonstrations using the existing SasView code as a backend in order to allow the larger group to make a decision later this year on the way forward. A number of the long-term changes planned for SasView (for example using Bumps as the fitting engine, re-working the data structures to include constraints information, and changing the way that models are interfaced) are also required to enable the development of a web-based system with access to a HPC backend.

The general conclusion was that all participants had had a fruitful week and look forward to the next Code Camp. It has been suggested that we might increase the frequency to every 6 months, but we should at least plan to meet next spring.

\

**Tickets Created and Addressed During the Code Camp**

Milestone: SasView 3.0.0 (13 matches)
-------------------------------------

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
<th><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></th>
<th><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></th>
<th><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></th>
<th><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></th>
<th><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><a href="/SasView/sasview/issues/392">SasView/sasview#392</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/392">Add new core shell ellipsoid model</a></td>
<td>Heenan</td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/390">SasView/sasview#390</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/390">Add rectangular pizm models</a></td>
<td>Gonzalez</td>
<td>Gonzales</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/383">SasView/sasview#383</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/383">Remove the dataset drop down on single fit pages</a></td>
<td>ajj</td>
<td>smk78</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/381">SasView/sasview#381</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/381">Fits saved in Cansas format do not fit the cansas format so they cannot be reloaded</a></td>
<td>krzywon</td>
<td>krzywon</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/380">SasView/sasview#380</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/380">Should be able to copy parameters in a way that is pasteable to excel etc</a></td>
<td></td>
<td>ajj</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/377">SasView/sasview#377</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/377">change title of simultaneous fit</a></td>
<td>butler</td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/376">SasView/sasview#376</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/376">Get build working on Mavericks (OS X 10.9)</a></td>
<td></td>
<td>ajj</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/373">SasView/sasview#373</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/373">Provide FAQ on website</a></td>
<td>smk78</td>
<td>smk78</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/361">SasView/sasview#361</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/361">Determine which versions of packages are being used vs nominal requirements</a></td>
<td>ajj</td>
<td>ajj</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/360">SasView/sasview#360</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/360">Clicking close button on main window raises exception</a></td>
<td>mathieu</td>
<td>mathieu</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/358">SasView/sasview#358</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/358">Problem with Box Averaging in Qx</a></td>
<td>krzywon</td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/352">SasView/sasview#352</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/352">SasView no longer writing CanSAS XML files compliant with the schema</a></td>
<td>King</td>
<td>smk78</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/347">SasView/sasview#347</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/347">Documentation for Pringles model</a></td>
<td>ajj</td>
<td>ajj</td>
</tr>
<tr class="even">
<td><h2 id="milestone-sasview-3.1.0-9-matches">Milestone: SasView 3.1.0 (9 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/389">SasView/sasview#389</a></td>
<td>wontfix</td>
<td><a href="/SasView/sasview/issues/389">Simultaneous Fit panel &quot;easy setup&quot; visually broken with wx 3.0</a></td>
<td>ajj</td>
<td>ajj</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/382">SasView/sasview#382</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/382">Add warning about using the dataset drop down on Batch page</a></td>
<td></td>
<td>smk78</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/374">SasView/sasview#374</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/374">Provide description of NIST 2D formats read by SasView</a></td>
<td>butler</td>
<td>smk78</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/369">SasView/sasview#369</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/369">Restructure documentation infrastructure - implement</a></td>
<td>King/Parker</td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/368">SasView/sasview#368</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/368">Restructure documentation infrastructure - agree technology/plan</a></td>
<td>Parker/Jackson/King/Butler</td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/366">SasView/sasview#366</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/366">Finish code reorg including removal of all mention of sans</a></td>
<td>krzywon</td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/364">SasView/sasview#364</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/364">Update trunk to wx 3.0</a></td>
<td>mathieu</td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/363">SasView/sasview#363</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/363">winFuncs problem</a></td>
<td></td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/362">SasView/sasview#362</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/362">Integrate BUMPS as new optimization engine</a></td>
<td>kienzle</td>
<td>butler</td>
</tr>
<tr class="odd">
<td><h2 id="milestone-sasview-4.0.0-1-match">Milestone: SasView 4.0.0 (1 match)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/385">SasView/sasview#385</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/385">provide reader for canSAS 2d (hdf5) format</a></td>
<td>krzywon</td>
<td>Tobias Richter</td>
</tr>
<tr class="even">
<td><h2 id="milestone-sasview-4.1.0-1-match">Milestone: SasView 4.1.0 (1 match)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/388">SasView/sasview#388</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/388">Fix License.txt</a></td>
<td>ajj</td>
<td>butler</td>
</tr>
<tr class="odd">
<td><h2 id="milestone-sasview-5.0.0-1-match">Milestone: SasView 5.0.0 (1 match)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/386">SasView/sasview#386</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/386">Data objects should be independent of gui</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="even">
<td><h2 id="milestone-admin-tasks-10-matches">Milestone: Admin Tasks (10 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/387">SasView/sasview#387</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/387">Need to verify UTK vs. Caltech License ownership</a></td>
<td>butler</td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/375">SasView/sasview#375</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/375">Need onboarding list</a></td>
<td>butler</td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/372">SasView/sasview#372</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/372">Build System consistency and robustness - scripts in repo</a></td>
<td>Tobias Richter</td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/371">SasView/sasview#371</a></td>
<td>obsolete</td>
<td><a href="/SasView/sasview/issues/371">Build System consistency and robustness - packages</a></td>
<td>Jackson/Krzywon/Doucet/Torben</td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/370">SasView/sasview#370</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/370">Build System consistency and robustness- wiki pages</a></td>
<td>Jackson</td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/367">SasView/sasview#367</a></td>
<td>obsolete</td>
<td><a href="/SasView/sasview/issues/367">easy developer setup</a></td>
<td>Parker</td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/365">SasView/sasview#365</a></td>
<td>invalid</td>
<td><a href="/SasView/sasview/issues/365">Verify Correctness of Shulz Zimm Distribution</a></td>
<td>gonzales/butler/ajj/heenan</td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/359">SasView/sasview#359</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/359">Reorganize users on danse.chem.utk.edu</a></td>
<td>butler</td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/349">SasView/sasview#349</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/349">Mac build failures</a></td>
<td>Peter Parker</td>
<td>ajj</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/348">SasView/sasview#348</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/348">License Survey</a></td>
<td>butler</td>
<td>ajj</td>
</tr>
<tr class="even">
<td><h2 id="milestone-sasview-5.1.0-1-match">Milestone: SasView 5.1.0 (1 match)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/379">SasView/sasview#379</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/379">Option to send data to fit panel cloned from existing one</a></td>
<td></td>
<td>ajj</td>
</tr>
<tr class="odd">
<td><h2 id="milestone-sasview-next-release-1-3-matches">Milestone: SasView Next Release +1 (3 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?time=2014-03-30..2014-04-07&amp;or&amp;changetime=2014-03-30..2014-04-07&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/391">SasView/sasview#391</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/391">Add Pegylated Vesicle Model</a></td>
<td>Gonzalez</td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/384">SasView/sasview#384</a></td>
<td>invalid</td>
<td><a href="/SasView/sasview/issues/384">Add Method to Save and Load Fitting Parameters When Saving/Loading Fits</a></td>
<td>krzywon</td>
<td>krzywon</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/378">SasView/sasview#378</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/378">Default &quot;load data&quot; directory to the last one used</a></td>
<td></td>
<td>ajj</td>
</tr>
</tbody>
</table>
