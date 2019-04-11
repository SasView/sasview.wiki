SasView Code Camp-III
=====================

*(Last edited: 13-Jan-2015)*

Introduction
------------

The third [​SasView](http://www.sasview.org/) Code Camp was held from February 11th to 20th 2015, hosted by the [​European Spallation Source](http://www.europeanspallationsource.se) and held at the [​ESS Data Management and Software Centre](http://europeanspallationsource.se/data-management-and-software) in Copenhagen.

Local arrangements were made by Torben Nielsen and Thomas Larsen with details on the [planning page](CodeCampIII_Planning) .

Initial goals set for the Code Camp
-----------------------------------

-   Release 3.1 preparation with the minimum requirements:
    -   New Models interface
    -   Wx 3.0 and new documentation in installer version
    -   Fix model documentation format to include implementation and testing
    -   BUMPS cleaned up and PARK removed
    -   Major bugs fixed
    -   Some new models added?
    -   IF POSSIBLE
        -   ticket [SasView/sasview\#410](/SasView/sasview/issues/410) addressed (acknowledgement and bug report in GUI)
        -   Address tickets [SasView/sasview\#388](/SasView/sasview/issues/388) (licensing)
-   Non Release based Goals:
    -   Easy developer set up - Ticket [SasView/sasview\#367](/SasView/sasview/issues/367)
    -   Create first draft of priority roadmap (from Monday Discussion) ticket [SasView/sasview\#435](/SasView/sasview/issues/435)
    -   Report on code camp activities
    -   IF POSSIBLE
        -   Unit testing working properly - ticket [SasView/sasview\#436](/SasView/sasview/issues/436)
        -   Paper started - ticket [SasView/sasview\#434](/SasView/sasview/issues/434)
        -   Advances on other projects which could involve providing a design or a report on options etc.

Participants
------------

|                        |                       |                      |
|------------------------|-----------------------|----------------------|
| Paul Butler (NIST)     | Steve King (ISIS)     | Andrew Jackson (ESS) |
| Jeff Krzywon (NIST)    | Peter Parker (ISIS)   | Torben Nielsen (ESS) |
| Paul Kienzle (NIST)    | Richard Heenan (ISIS) | Jurrian Bakker (DUT) |
| David Mannicke (ANSTO) | Miguel Gonzales (ILL) | Wim Bouwman (DUT)    |

Photos
------

Check back soon

Progress and Outcomes
---------------------

The Code Camp gathered 10 developers working full time for over a week on the SasView code base. Further, the team was joined in the latter half of the camp by 2 new developers (Wim Bouwman and Jurrian Bakker from TUD) interested in adding support for SESANS data to the SasView package.

The Camp began with an [introduction by Paul Butler](attachments/CodeCampIII_CodeCampIIIKickOff.pptx "Attachment 'CodeCampIIIKickOff.pptx' in CodeCampIII") [​](attachments/CodeCampIII_CodeCampIIIKickOff.pptx "Download") outlining the goals for the week. Three major themes were identified as critical to the long term viability of SasView as a collaborative, community project: good and well maintained documentation, both user and developer, low barrier to entry for new developers, and ease of including new models both for developers and users. A [schedule and series of work packages](CodeCampIII_ScheduleAndWork) were formulated to guide the work.

Besides addressing feature requests and bug fixes, the first task was to migrate the SasView code repository from SourceForge, which has been problematic of late, to Github. This was successfully accomplished. Migration included redirecting host names, editing trac and web pages, moving web pages hosting from UTK to github as well as updating all the developer machines. In the process the final phase of renaming and reorganizing the folders in the SasView tree was completed. The official build servers and Jenkins site were moved to the DMSC servers and the development finally moved from using the old Wx 2.8 to using Wx 3.0.

The move to Wx 3.0 enabled the work on documentation begun at Code Camp II, addressing the first theme above, to be completed with a porting of all the non-model documentation to RST files that can be built by Sphinx. The use of Sphinx also allows the new documentation to be integrated into the GUI as well as be delivered to the web. The opportunity was take to simplify that part of the GUI code in the process. Most of the non-model documentation was also carefully edited and updated. This restructuring means that both the user documentation, and the developer documentation, (provided in the docstrings included in the code), are automatically generated and can be pushed to the website with each build. Further simplification is expected when the new model structure discussed below is completed. Thus the task of editing and updating user documentation is now more manageable and should allow for better and more timely upkeep as we move forward. Meanwhile the ease of access to the developer documentation should encourage better code documentation and starts addressing the second theme of lowering the barrier to entry for new developers.

With respect to that second theme, getting a developer environment properly installed has historically been a huge barrier, both for “amateur” developers lacking experience in installing the plethora of required packages and getting them running together, and for more professional programmers who may have a number of the wrong versions of required packages already installed. To address both issues, as well as others, such as ensuring that new required packages get propagated easily to developers and build machines, the Anaconda scientific python distribution was explored. This looks like a promising solution and significant progress was made in implementing it.

In order to address the third theme, a very large effort to completely restructure the models interface, move models into an independent package and support GPU computing was begun and, while not finished, progressed far enough that a code branch integrating the new sasmodels package into SasView was created. Approximately a quarter of the existing models were moved to the new package during the code camp. The next steps are to move the remaining models, integrate magnetic models, ensure full test coverage, and generate a build with the new package for beta testing. This work was much more ambitious than originally envisaged, but it provides major advantages and it was determined that it was better done as one integrated effort rather than piece by piece. When complete, the learning curve for developers adding a new model should drop from many days to a few hours while implementing a new model should also drop from a day or more to a few hours at most. User supplied models will have full access to the SasView infrastructure (in particular the polydispersity algorithms) and will be able to be supplied in C as well as python. As an added bonus, SasView will gain transparent access to multiprocessing and GPUs on many computers.

The SESANS project, a completely new feature, championed by the Delft group, progressed remarkably rapidly, partly aided by the new models interface. Delft format data is now recognized by, and can be loaded into, SasView. Further, the current sasmodels can be used (by running through a Hankel transform routine), in conjunction with the BUMPS optimization engine, to fit the data. Thus SESANS data can now be analyzed with SasView using the command line using any models which have been ported to the new structure. Adding support for analytical SESANS models and fully integrating with the GUI will be the next steps. A [report of SESANS activities](attachments/CodeCampIII_SESANSinSASVIEW5.pdf "Attachment 'SESANSinSASVIEW5.pdf' in CodeCampIII") [​](attachments/CodeCampIII_SESANSinSASVIEW5.pdf "Download") at the camp is attached

Finally, the group spent a half day discussing the long term needs, desires and dreams for the future of SasView. Questions discussed ranged from technologies to use and where they are currently headed, to immediate requests from instrument scientists at facilities, to key new features, and to visions for pipelining, web applications and submission of large calculations to clusters. Priorities were also touched upon. The goal is to use that discussion to develop the first roadmap document for the project, an exercise currently underway.

Next Steps
----------

At the end of the camp, the progress on all of the work packages was assessed and it was decided that the migration of models to the new, separate, models package should not hold up a 3.1 release which has other significant enhancements over 3.0. Thus the release plan is for a 3.1 release incorporating the new documentation, the move to wx3.0, BUMPS as the only optimiser and bug fixes. There will then be a 4.0 release later in the year making use of the new models package which will enable simpler adding of new models and GPU acceleration.

The management team is currently formulating a roadmap document which will be circulated for comment amongst the developers before a public version is released.

The developers will continue to migrate models to the new sasmodels package and the necessary work to integrate it with the building of SasView will be performed.

Tickets Created and Addressed During the Code Camp
--------------------------------------------------

Work Package: Reporting Enhancements (1 match)
----------------------------------------------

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
<th><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></th>
<th><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></th>
<th><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></th>
<th><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></th>
<th><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><a href="/SasView/sasview/issues/466">SasView/sasview#466</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/466">Remove all references to DANSE from user feedback messages</a></td>
<td></td>
<td>smk78</td>
</tr>
<tr class="even">
<td><h2 id="work-package-sesans-integration-10-matches">Work Package: SESANS Integration (10 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/487">SasView/sasview#487</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/487">SESANS with finite acceptance angles</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/486">SasView/sasview#486</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/486">SESANS for anistropic scattering</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/485">SasView/sasview#485</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/485">resolution for SESANS model</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/481">SasView/sasview#481</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/481">SESANS into GUI Design</a></td>
<td>ajj</td>
<td>pkienzle</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/480">SasView/sasview#480</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/480">BUMPS fit of SESANS</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/479">SasView/sasview#479</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/479">Hankel transform</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/478">SasView/sasview#478</a></td>
<td>duplicate</td>
<td><a href="/SasView/sasview/issues/478">SESANS data loader</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/477">SasView/sasview#477</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/477">analytical models for sesans</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/476">SasView/sasview#476</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/476">add SESANS reader</a></td>
<td></td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/475">SasView/sasview#475</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/475">add support for sesans to sasmodels</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="even">
<td><h2 id="work-package-sasmodels-redesign-11-matches">Work Package: SasModels Redesign (11 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/496">SasView/sasview#496</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/496">Check all models for order of parameters being passed</a></td>
<td>richardh</td>
<td>ajj</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/494">SasView/sasview#494</a></td>
<td>obsolete</td>
<td><a href="/SasView/sasview/issues/494">Be able to use new models from sasmodels alongside sas.models models</a></td>
<td>ajj</td>
<td>ajj</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/465">SasView/sasview#465</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/465">allow inf/-inf for model limits</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/454">SasView/sasview#454</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/454">sasmodels unit testing</a></td>
<td></td>
<td>ajj</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/452">SasView/sasview#452</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/452">Packaging of sasmodels (build scripts etc)</a></td>
<td>trnielsen</td>
<td>ajj</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/451">SasView/sasview#451</a></td>
<td>wontfix</td>
<td><a href="/SasView/sasview/issues/451">Autogenerate sasmodel &quot;shims&quot;</a></td>
<td></td>
<td>ajj</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/450">SasView/sasview#450</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/450">Be able to set choice of device for OpenCL</a></td>
<td></td>
<td>ajj</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/449">SasView/sasview#449</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/449">Default to GPU when using OpenCL</a></td>
<td></td>
<td>ajj</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/448">SasView/sasview#448</a></td>
<td>wontfix</td>
<td><a href="/SasView/sasview/issues/448">Python polydispersity</a></td>
<td></td>
<td>ajj</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/447">SasView/sasview#447</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/447">Problem with slit smearing</a></td>
<td></td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/318">SasView/sasview#318</a></td>
<td>obsolete</td>
<td><a href="/SasView/sasview/issues/318">Provide a way for plugin models to use the built-in polydispersity functions</a></td>
<td></td>
<td>stephen.king@stfc.ac.uk</td>
</tr>
<tr class="odd">
<td><h2 id="work-package-sasview-admin-12-matches">Work Package: SasView Admin (12 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/468">SasView/sasview#468</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/468">write and submit abstract for SAS 2015</a></td>
<td>mathieu</td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/463">SasView/sasview#463</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/463">Create SasView organanization and resolve ownership issues</a></td>
<td></td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/456">SasView/sasview#456</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/456">Remove references to sourceforge</a></td>
<td></td>
<td>ajj</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/446">SasView/sasview#446</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/446">Obtain DOI for Sasview releases</a></td>
<td>ajj</td>
<td>ajj</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/445">SasView/sasview#445</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/445">fix links on webpages</a></td>
<td></td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/444">SasView/sasview#444</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/444">SasView/sasview#444</a></td>
<td></td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/443">SasView/sasview#443</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/443">change CNAME for www.sasview.org to point to github page</a></td>
<td>butler</td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/441">SasView/sasview#441</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/441">Set up build jobs for bumps and periodictable in Jenkins</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/440">SasView/sasview#440</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/440">migrate repository to github</a></td>
<td>ajj</td>
<td>ajj</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/439">SasView/sasview#439</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/439">Migrate mailing lists away from sourceforge</a></td>
<td></td>
<td>ajj</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/438">SasView/sasview#438</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/438">Integrate user and developer websites</a></td>
<td>ajj</td>
<td>ajj</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/410">SasView/sasview#410</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/410">Provide acknowledgement text from UI</a></td>
<td></td>
<td>smk78</td>
</tr>
<tr class="odd">
<td><h2 id="work-package-sasview-bug-fixing-17-matches">Work Package: SasView Bug Fixing (17 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/493">SasView/sasview#493</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/493">Breaking Averaging Unit Tests</a></td>
<td>krzywon</td>
<td>krzywon</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/492">SasView/sasview#492</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/492">Broken SciPyFit Unit Tests</a></td>
<td>krzywon</td>
<td>krzywon</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/489">SasView/sasview#489</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/489">Fix menu bar on generic scattering calculator tool</a></td>
<td></td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/484">SasView/sasview#484</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/484">Box Sum slicer parameter boxes are no longer editable on Windows</a></td>
<td></td>
<td>smk78</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/471">SasView/sasview#471</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/471">Refactor report dialog code</a></td>
<td></td>
<td>mathieu</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/470">SasView/sasview#470</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/470">Report print preview is broken</a></td>
<td>mathieu</td>
<td>mathieu</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/469">SasView/sasview#469</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/469">&quot;Paste&quot; functionality broken</a></td>
<td>LauraamForster</td>
<td>mathieu</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/467">SasView/sasview#467</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/467">fix normalization for angular dispersion</a></td>
<td>pkienzle</td>
<td>pkienzle</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/464">SasView/sasview#464</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/464">fit panel not defaulting to min and max from model definition</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/460">SasView/sasview#460</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/460">find and remove rogue print statement</a></td>
<td>butler</td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/455">SasView/sasview#455</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/455">Error boxes in Fit panel appear and disappear randomly</a></td>
<td>gonzalezm</td>
<td>gonzalezm</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/423">SasView/sasview#423</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/423">Provide better error message when CanSAS file has invalid units</a></td>
<td></td>
<td>smk78</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/417">SasView/sasview#417</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/417">Failure to assign model when using attached data file</a></td>
<td>krzywon</td>
<td>ajj</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/413">SasView/sasview#413</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/413">Investigate why Image Viewer tool is not loading .TIF or .BMP</a></td>
<td></td>
<td>smk78</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/412">SasView/sasview#412</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/412">Remove .TIF extension form Load Data file extension filter</a></td>
<td></td>
<td>smk78</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/411">SasView/sasview#411</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/411">Error in report output for fixed parameters</a></td>
<td></td>
<td>Richard Heenan</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/382">SasView/sasview#382</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/382">Add warning about using the dataset drop down on Batch page</a></td>
<td></td>
<td>smk78</td>
</tr>
<tr class="even">
<td><h2 id="work-package-sasview-documentation-11-matches">Work Package: SasView Documentation (11 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/495">SasView/sasview#495</a></td>
<td>obsolete</td>
<td><a href="/SasView/sasview/issues/495">Several model file docstrings are incorrectly formatted</a></td>
<td></td>
<td>smk78</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/491">SasView/sasview#491</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/491">Proof read Sphinx help docs</a></td>
<td>smk78</td>
<td>smk78</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/490">SasView/sasview#490</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/490">Finish porting old html help docs to rst</a></td>
<td>smk</td>
<td>smk78</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/474">SasView/sasview#474</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/474">get models Detail button pointing to proper sphinx documentation</a></td>
<td>butler</td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/473">SasView/sasview#473</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/473">Remove help_panel files and calls thereto</a></td>
<td>butler</td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/472">SasView/sasview#472</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/472">Fix broken help on load image</a></td>
<td>butler</td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/462">SasView/sasview#462</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/462">Need to update wiki pages</a></td>
<td>butler</td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/461">SasView/sasview#461</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/461">clean up Jae-Hie's old website</a></td>
<td>butler</td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/458">SasView/sasview#458</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/458">Fix access to online documentation</a></td>
<td></td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/453">SasView/sasview#453</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/453">Integration of sasmodels documentation with SasView</a></td>
<td>smk78</td>
<td>ajj</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/432">SasView/sasview#432</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/432">Non Model Documentation needs to be ported to ReST</a></td>
<td></td>
<td>butler</td>
</tr>
<tr class="odd">
<td><h2 id="work-package-sasview-framework-enhancements-2-matches">Work Package: SasView Framework Enhancements (2 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/457">SasView/sasview#457</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/457">Need to streamline requiring new version of packages</a></td>
<td></td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/366">SasView/sasview#366</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/366">Finish code reorg including removal of all mention of sans</a></td>
<td>krzywon</td>
<td>butler</td>
</tr>
<tr class="odd">
<td><h2 id="work-package-sasview-gui-enhancements-1-match">Work Package: SasView GUI Enhancements (1 match)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/483">SasView/sasview#483</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/483">control order in which fit parameters appear in gui</a></td>
<td>richardh</td>
<td>richardh</td>
</tr>
<tr class="even">
<td><h2 id="work-package-sasview-gui-redesign-1-match">Work Package: SasView GUI Redesign (1 match)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/488">SasView/sasview#488</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/488">Add help button to panels</a></td>
<td></td>
<td>butler</td>
</tr>
<tr class="odd">
<td><h2 id="work-package-sasview-qa-and-testing-4-matches">Work Package: SasView QA and testing (4 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?time=2015-02-11..2015-02-21&amp;or&amp;changetime=2015-02-11..2015-02-21&amp;group=workpackage&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/482">SasView/sasview#482</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/482">lamellarFFHG investigate polydisp integration</a></td>
<td>richardh</td>
<td>richardh</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/459">SasView/sasview#459</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/459">Set logging to capture warnings</a></td>
<td></td>
<td>ajj</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/442">SasView/sasview#442</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/442">Edit Pylint preferences</a></td>
<td></td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/437">SasView/sasview#437</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/437">Replace pisa with xhtml2pdf</a></td>
<td>mathieu</td>
<td>ajj</td>
</tr>
</tbody>
</table>
