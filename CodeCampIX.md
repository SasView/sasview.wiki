Code Camp IX
============

The ninth SasView Code Camp was be held in Grenoble, France starting March 25th 2019.

Planning details are on the [Planning Page](CodeCampIX_Planning)

Photos
------

All the photos from the code camp can be found on Flickr here: [​SasView Code Camp IX](https://www.flickr.com/photos/andrewjjackson/albums/72157707782093654)

Workgroups/Work topics
----------------------

The following is a list of proposed areas pulled from current tickets, work packages, and recent discussions and feedback on major areas of interest. Should you have requests please let the management team know! These can serve as a starting point for organizing the workflow at Code Camp but the participants ultimately will decide what they can/desire to contribute. In that vein, here there is a list of suggestions and you should look at the work and decide where your talents are best employed if you don't already have a specific project you came to work on.

| Topic                                                                                                                   | Owner          | Participants                                         | Relevant Tickets etc                                                                                                                                                                                                                                                                                 |
|-------------------------------------------------------------------------------------------------------------------------|----------------|------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Sasview 5.0 Package (check and close tickets, fix bugs, etc)                                                            | Piotr Rozyczko | Piotr, Miguel, Washington, Breßler, Heenan, Ford     | [5.0 Ticket](http://trac.sasview.org/query?status=accepted&status=assigned&status=new&status=reopened&milestone=SasView+5.0.0&col=id&group=milestone&col=summary&col=status&col=type&col=priority&col=owner&order=priority)                                                                          |
| Models Package (new, check, fix, docs etc)                                                                              | Paul Butler    | Paul, Miguel, Honecker, Dresen, Liu, Li, Cheng, Ford | [Model Tickets](http://trac.sasview.org/query?status=accepted&status=assigned&status=new&status=reopened&workpackage=SasModels+New+Model&workpackage=SasModels+Model+Issues&group=workpackage&col=id&col=summary&col=status&col=type&col=priority&col=milestone&col=owner&report=12&order=milestone) |
| Beta Approximation Package                                                                                              | Richard Heenan | Liu, Heenan, Ford                                    | [Beta Approximation Project Tickets](http://trac.sasview.org/query?status=accepted&status=assigned&status=new&status=reopened&workpackage=Beta+Approximation+Project&group=workpackage&col=id&col=summary&col=status&col=type&col=priority&col=milestone&col=owner&report=12&order=milestone)        |
| Tutorials & Documentation Package                                                                                       | Steve King     | Steve, Paul B.                                       | [Documentation Tickets](http://trac.sasview.org/query?status=accepted&status=assigned&status=new&status=reopened&workpackage=SasView+Documentation&group=workpackage&col=id&col=summary&col=status&col=type&col=priority&col=milestone&col=owner&report=12&order=milestone)                          |
| McSAS integration package                                                                                               | Ingo Breßler   | Breßler, (Pauw)                                      | [McSAS tickets](http://trac.sasview.org/query?status=accepted&status=assigned&status=new&status=reopened&workpackage=McSAS+Integration+Project&group=workpackage&col=id&col=summary&col=status&col=type&col=priority&col=milestone&col=owner&report=12&order=milestone)                              |
| SasView Publication Database Package                                                                                    | Jeff Krzywon   | Krzywon(remotely)                                    | [SasView/sasview\#617](/SasView/sasview/issues/617)                                                                                                                                                                                                                                                  |
| Magnetic Scattering/pol beam Package                                                                                    |                | Honecker, Dresen, (Maranville)                       | [Magnetic SANS](CodeCampIX_MagenticSANS)                                                                                                                                                                                                                                                             |
| SysAdmin Package (FIX mail archive, move to new DANSE machine, fix twitter and slack feeds, Trac→GitHub migration, etc) | Andrew Jackson | Jackson, Wojciech, Snow                              | [Support Infrastructure Tickets](http://trac.sasview.org/query?status=accepted&status=assigned&status=new&status=reopened&workpackage=Support+Infrastructure&group=workpackage&col=id&col=summary&col=status&col=type&col=priority&col=milestone&col=owner&report=12&order=priority)                 |
| Bug Fixing SPRINT?                                                                                                      |                | EVERYONE?                                            | [Bug Tickets](http://trac.sasview.org/query?status=accepted&status=assigned&status=new&status=reopened&workpackage=SasView+Bug+Fixing&group=workpackage&col=id&col=summary&col=status&col=type&col=priority&col=milestone&col=owner&report=12&order=priority)                                        |

Work Done
---------

**Tickets Created and Addressed During the Code Camp**

Milestone: SasView 5.0.0 (5 matches)
------------------------------------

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
<th><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></th>
<th><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></th>
<th><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></th>
<th><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></th>
<th><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><a href="/SasView/sasmodels/issues/199">SasView/sasmodels#199</a></td>
<td></td>
<td><a href="/SasView/sasmodels/issues/199">Prefactor calculation when there are both P(Q) and S(Q)</a></td>
<td>yunliu</td>
<td>yunliu</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1272">SasView/sasview#1272</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1272">Problem with non latin characters in username</a></td>
<td>piotr</td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1122">SasView/sasview#1122</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1122">multiple scattering</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/791">SasView/sasview#791</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/791">Add GUI triggers for compare, docview and user tests from the plugin editor.</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/242">SasView/sasview#242</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/242">Plots should be linked to fits.</a></td>
<td></td>
<td>ajjackson</td>
</tr>
<tr class="even">
<td><h2 id="milestone-sasview-4.2.2-2-matches">Milestone: SasView 4.2.2 (2 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1283">SasView/sasview#1283</a></td>
<td>duplicate</td>
<td><a href="/SasView/sasview/issues/1283">Default parameters for RPA model are generating an invalid example plot</a></td>
<td></td>
<td>smk78</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1276">SasView/sasview#1276</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/1276">Clarify no longer any pure python orientation/magnetism plugin support in docs</a></td>
<td>smk78</td>
<td>smk78</td>
</tr>
<tr class="even">
<td><h2 id="milestone-admin-tasks-8-matches">Milestone: Admin Tasks (8 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1284">SasView/sasview#1284</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/1284">Recreate missing mailing list archives from personal mailbox</a></td>
<td>ajj</td>
<td>ajj</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1279">SasView/sasview#1279</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1279">Migration from trac wiki to GitHub wiki</a></td>
<td>ricardo</td>
<td>ajj</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1278">SasView/sasview#1278</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1278">Migration from Trac to GitHub issues</a></td>
<td>ricardo</td>
<td>ajj</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1090">SasView/sasview#1090</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/1090">Finalise user mailing list move and close old mailing lists</a></td>
<td></td>
<td>ajj</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/811">SasView/sasview#811</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/811">Move All Package Dependencies to a Single Place</a></td>
<td>piotr</td>
<td>ajj</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/697">SasView/sasview#697</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/697">Update check_packages to flag required package versions</a></td>
<td>tim</td>
<td>smk78</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/617">SasView/sasview#617</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/617">Create web page / section with list of publications using SasView.</a></td>
<td>krzywon</td>
<td>ajj</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/394">SasView/sasview#394</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/394">Fix problem with with dire install warnings from OS</a></td>
<td>piotr</td>
<td>butler</td>
</tr>
<tr class="even">
<td><h2 id="milestone-sasview-4.3.0-24-matches">Milestone: SasView 4.3.0 (24 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1286">SasView/sasview#1286</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1286">matplotlib has remove hold() method</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasmodels/issues/200">SasView/sasmodels#200</a></td>
<td></td>
<td><a href="/SasView/sasmodels/issues/200">Form factor for two correlated spherical particles</a></td>
<td>Tianfu</td>
<td>Tianfu</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1285">SasView/sasview#1285</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1285">Change source links in model docs to local paths</a></td>
<td></td>
<td>smk78</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1281">SasView/sasview#1281</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1281">In 4.2 polydisperse hollow_cylinder @S(Q) fails</a></td>
<td>pkienzle</td>
<td>richardh</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1280">SasView/sasview#1280</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1280">vesicle @ structure_factor incorrect</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1277">SasView/sasview#1277</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1277">Windows does not pull in build number</a></td>
<td></td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1266">SasView/sasview#1266</a></td>
<td>wontfix</td>
<td><a href="/SasView/sasview/issues/1266">Many models do not have their equation in the documentation</a></td>
<td></td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasmodels/issues/188">SasView/sasmodels#188</a></td>
<td>wontfix</td>
<td><a href="/SasView/sasmodels/issues/188">S(Q) models need function descriptions in documentation</a></td>
<td></td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1193">SasView/sasview#1193</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/1193">document limits on parameter ranges for Hayter-Penfold structure factor</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasmodels/issues/178">SasView/sasmodels#178</a></td>
<td>fixed</td>
<td><a href="/SasView/sasmodels/issues/178">&quot;Writing a Plugin Model&quot; does not explain function &quot;random&quot;</a></td>
<td></td>
<td>Joachim Wuttke</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasmodels/issues/177">SasView/sasmodels#177</a></td>
<td></td>
<td><a href="/SasView/sasmodels/issues/177">Doubts about Onion Doc</a></td>
<td></td>
<td>Joachim Wuttke</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1137">SasView/sasview#1137</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1137">verify and document up_frac_i and up_frac_f calculations for magnetic models</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1135">SasView/sasview#1135</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1135">Reproducible thread error in bumps on Mac OS</a></td>
<td>wojciech</td>
<td>smk78</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1115">SasView/sasview#1115</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1115">Remove camel case from unified_power_Rg</a></td>
<td>butler</td>
<td>smk78</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1084">SasView/sasview#1084</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1084">opencl memory errors during fits</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1072">SasView/sasview#1072</a></td>
<td>wontfix</td>
<td><a href="/SasView/sasview/issues/1072">Should we use Dispersity instead of Polydispersity/Monodispersity?</a></td>
<td></td>
<td>smk78</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1010">SasView/sasview#1010</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1010">Provide new tutorial materials</a></td>
<td></td>
<td>smk78</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasmodels/issues/146">SasView/sasmodels#146</a></td>
<td>fixed</td>
<td><a href="/SasView/sasmodels/issues/146">Add link to source code of each model to model documentation</a></td>
<td>smk78</td>
<td>ajj</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/968">SasView/sasview#968</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/968">Add notes to doc about fitting integer parameters</a></td>
<td>smk78</td>
<td>pkienzle</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasmodels/issues/145">SasView/sasmodels#145</a></td>
<td></td>
<td><a href="/SasView/sasmodels/issues/145">autogenerated plot in doc for rpa is not helpful</a></td>
<td></td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasmodels/issues/143">SasView/sasmodels#143</a></td>
<td></td>
<td><a href="/SasView/sasmodels/issues/143">hayter_msa S(Q) - possible limitations or numerical instabilities</a></td>
<td></td>
<td>richardh</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/928">SasView/sasview#928</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/928">Improve smearing help</a></td>
<td>smk78</td>
<td>smk78</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasmodels/issues/137">SasView/sasmodels#137</a></td>
<td></td>
<td><a href="/SasView/sasmodels/issues/137">Create proper Unit Testing directory structure for SasModels</a></td>
<td>richardh</td>
<td>piotr</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasmodels/issues/106">SasView/sasmodels#106</a></td>
<td>fixed</td>
<td><a href="/SasView/sasmodels/issues/106">Check all model documentation for standardization</a></td>
<td>butler</td>
<td>butler</td>
</tr>
<tr class="even">
<td><h2 id="milestone-sasview-5.1.0-5-matches">Milestone: SasView 5.1.0 (5 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1290">SasView/sasview#1290</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1290">Use resolution calculator to define dqx/dqy for fit page</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1289">SasView/sasview#1289</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1289">Add McSAS as optimizer</a></td>
<td>ibressler</td>
<td>ibressler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1288">SasView/sasview#1288</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1288">build fitting options from optimizer defaults automatically</a></td>
<td>ibressler</td>
<td>ibressler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1287">SasView/sasview#1287</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1287">abstract optimizer handling</a></td>
<td>ibressler</td>
<td>ibressler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/246">SasView/sasview#246</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/246">Ability to plot the distribution functions from polydispersity</a></td>
<td></td>
<td>ajjackson</td>
</tr>
<tr class="odd">
<td><h2 id="milestone-sasview-next-release-1-8-matches">Milestone: SasView Next Release +1 (8 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1282">SasView/sasview#1282</a></td>
<td>duplicate</td>
<td><a href="/SasView/sasview/issues/1282">Provide enhanced plugin testing in GUI</a></td>
<td></td>
<td>smk78</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1164">SasView/sasview#1164</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1164">General documentation for beta(Q) modification of S(Q)</a></td>
<td>richardh</td>
<td>richardh</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1024">SasView/sasview#1024</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/1024">Include sasmodels api docs in sasview developer documentation</a></td>
<td>ajj</td>
<td>ajj</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/799">SasView/sasview#799</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/799">Update plugin model documentation and testing</a></td>
<td>smk78</td>
<td>smk78</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/661">SasView/sasview#661</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/661">What should we do with the (short) model description?</a></td>
<td></td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/647">SasView/sasview#647</a></td>
<td>obsolete</td>
<td><a href="/SasView/sasview/issues/647">Review User Documentation</a></td>
<td></td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/512">SasView/sasview#512</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/512">Add documentation for BUMPS usage and integrate rst files to SasView from BUMPS repo</a></td>
<td>pkienzle</td>
<td>butler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/426">SasView/sasview#426</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/426">Add model for cubic sponge phase</a></td>
<td>none</td>
<td>ajj</td>
</tr>
<tr class="odd">
<td><h2 id="milestone-sasmodels-1.0-3-matches">Milestone: sasmodels 1.0 (3 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?time=2019-03-23..2019-04-01&amp;or&amp;changetime=2019-03-23..2019-04-01&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasmodels/issues/202">SasView/sasmodels#202</a></td>
<td></td>
<td><a href="/SasView/sasmodels/issues/202">OpenCL driver null when running GPU test</a></td>
<td>wojciech</td>
<td>wojciech</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasmodels/issues/201">SasView/sasmodels#201</a></td>
<td></td>
<td><a href="/SasView/sasmodels/issues/201">Add superball form factor</a></td>
<td>DomiDre</td>
<td>DomiDre</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1028">SasView/sasview#1028</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/1028">pearl_necklace - check equation in documentation</a></td>
<td>ajj</td>
<td>richardh</td>
</tr>
</tbody>
</table>

SasView 5.0 Developer Tools Links
---------------------------------

FOR 5.0 GUI work ONLY:

-   JIRA : [​https://jira.esss.lu.se/secure/RapidBoard.jspa?rapidView=692&quickFilter=2252](https://jira.esss.lu.se/secure/RapidBoard.jspa?rapidView=692&quickFilter=2252)
-   Conda setup for 5.0: <http://trac.sasview.org/wiki/DevNotes/DevGuide/CondaDevSetup5.0> \]

OTHERWISE:

-   Conda setup 4.0 <http://trac.sasview.org/wiki/DevNotes/DevGuide/CondaDevSetup4.x>

AND:

-   Jenkins: [​https://jenkins.esss.dk/sasview-beta/](https://jenkins.esss.dk/sasview-beta/)
-   Github: [​https://github.com/sasview](https://github.com/sasview)
-   Trac: [​http://trac.sasview.org](http://trac.sasview.org)

Agenda (tentative)
------------------

<table>
<colgroup>
<col width="100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><h3 id="monday-march-25th">Monday March 25th</h3></td>
</tr>
<tr class="even">
<td><ul>
<li>09:00 Arrival at ESRF/ILL site</li>
<li>09:15 Introduction to the site and computer setup</li>
<li>09:30 Code Camp Plan Discussion</li>
<li>10:10 Split
<ul>
<li>New developer orientation</li>
<li>Regulars - start working</li>
</ul></li>
<li>12:15 Lunch</li>
<li>13:30 Split
<ul>
<li>Regulars - work</li>
</ul></li>
<li>15:30 work</li>
<li>20:00 Dinner</li>
</ul></td>
</tr>
<tr class="odd">
<td><h3 id="tuesday-march-26th">Tuesday March 26th</h3></td>
</tr>
<tr class="even">
<td><ul>
<li>9:10 Arrival at ESRF/ILL site</li>
<li>9:15 start work</li>
<li>12:00 Lunch</li>
<li>13:00 Work</li>
<li>15:00 Split
<ul>
<li>Work</li>
<li><a href="CodeCampIX_BreakOut1">Discussion I:</a> From Roadmap - Next sasmodels enhancements discussion (reparametrize models, other structure factors, scatter 2D modeling, 1D oriented data, etc); New item - computational speeds - benchmarking, exploring integration options, etc</li>
</ul></li>
<li>17:30 Work</li>
<li>20:00 Dinner</li>
</ul></td>
</tr>
<tr class="odd">
<td><h3 id="wednesday-march-27th">Wednesday March 27th</h3></td>
</tr>
<tr class="even">
<td><ul>
<li>9:00 Arrival at ESRF/ILL site - start Work</li>
<li>9:05 Daily issues discussion</li>
<li>9:30 split
<ul>
<li>New developer orientation</li>
<li>Work</li>
</ul></li>
<li>12:15 Lunch</li>
<li>13:30 Split
<ul>
<li>New developer orientation</li>
<li>Work</li>
<li><a href="CodeCampIX_TOFResolutionBreakout">TOF resolution</a> : How to calculate/represent TOF resolution</li>
</ul></li>
<li>15:30 Work</li>
<li>20:00 Dinner</li>
</ul></td>
</tr>
<tr class="odd">
<td><h3 id="thursday-march-28th">Thursday March 28th</h3></td>
</tr>
<tr class="even">
<td><ul>
<li>09:00 Arrival at ESRF/ILL site</li>
<li>9:15 start work</li>
<li>12:15 Lunch</li>
<li>13:30 Work</li>
<li>20:00 Dinner</li>
</ul></td>
</tr>
<tr class="odd">
<td><h3 id="friday-march-29th">Friday March 29th</h3></td>
</tr>
<tr class="even">
<td><ul>
<li>9:00 Arrival at ESRF/ILL site - start Work</li>
<li>9:15 start work</li>
<li>12:15 Lunch</li>
<li>13:30 <a href="CodeCampIX_RoadmapDiscuss">**General Discussion**</a>
<ul>
<li>From Roadmap: expanding and engaging a broader community</li>
<li>Roadmap assessment and updates</li>
</ul></li>
<li>15:30 work</li>
<li>20:00 Dinner</li>
</ul></td>
</tr>
<tr class="odd">
<td><h3 id="saturday-march-30th">Saturday March 30th</h3></td>
</tr>
<tr class="even">
<td><ul>
<li>9:00 Arrival at ESRF/ILL site - start Work</li>
<li>9:15 start work</li>
<li>12:45 Lunch</li>
<li>13:00 Work</li>
<li>16:00 Knock off early</li>
</ul></td>
</tr>
<tr class="odd">
<td><h3 id="sunday-march-31st">Sunday March 31st</h3></td>
</tr>
<tr class="even">
<td><ul>
<li>9:30 Arrival at ESRF/ILL site - start Work</li>
<li>9:15 start work</li>
<li>12:15 Lunch</li>
<li>13:30 FINAL SPRINT</li>
</ul></td>
</tr>
</tbody>
</table>

Participants (current list)
---------------------------

|                     |             |            |            |                                  |                                                                                                                |
|---------------------|-------------|------------|------------|----------------------------------|----------------------------------------------------------------------------------------------------------------|
| Participant         | Affiliation | Arrival    | Departure  | Hotel                            | Notes                                                                                                          |
| Paul Butler         | NIST        | 2019-03-23 | 2019-04-01 | Europole booked                  | Arrive Geneva (GVA) Sat morning return from GVA Monday noon. Will return for simSAS but NOT staying for Mantid |
| Andrew Jackson      | ESS         | 2019-03-23 |            | AirBnB booked                    | Staying for Mantid and simSAS                                                                                  |
| Wojtek Potrzebowski | ESS         | 2019-03-24 | 2019-03-31 | Europole booked                  | coming late on 24th                                                                                            |
| Piotr Rozyczko      | ESS         | 2019-03-24 | 2019-03-31 | Europole booked                  |                                                                                                                |
| Ricardo Ferraz Leal | ORNL        | 2019-03-24 | 2019-04-08 | Airbnb                           | Staying for Mantid. Traveling to Paris then TGV to Grenoble.                                                   |
| Steve King          | ISIS        | 2019-03-24 | 2019-04-05 | Europole to Apr 1, then Le Grand | Arrive BA358 16:00 LYS. Depart 17:35 Fri 5; staying for Mantid but *not* simSAS                                |
| Richard Heenan      | ISIS        | 2019-03-24 | 2019-03-31 | Europole                         | Arrive BA358 16:00 LYS. Depart 17:35 Sun 31                                                                    |
| Adam Washington     | ISIS        | 2019-03-24 | 2019-04-05 | Europole                         | Arrive BA358 16:00 LYS. Depart 17:35 Sun 31                                                                    |
| Tianfu Li           | CARR        | 2019-03-24 | 2019-04-06 | Europole booked                  | awaiting VISA                                                                                                  |
| Dongfeng Chen       | CARR        | 2019-03-24 | 2019-04-06 | Europole booked                  | awaiting VISA                                                                                                  |
| Yun Liu             | NIST        | 2019-03-24 | 2019-03-28 | Europole booked                  |                                                                                                                |
| Miguel A. Gonzalez  | ILL         | 2019-03-25 | 2019-03-31 | Local                            |                                                                                                                |
| Ingo Breßler        | BAM         | 2019-03-24 | 2019-03-30 | Europole                         | all booked                                                                                                     |
| Dirk Honecker       | ILL         | 2019-03-25 | 2019-03-31 | Local                            |                                                                                                                |
| Dominique Dresen    | U. Cologne  | 2019-03-27 | 2019-03-31 |                                  |                                                                                                                |
| Rachel Ford         | Caltech     |            |            | Europole                         |                                                                                                                |
