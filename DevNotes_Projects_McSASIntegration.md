McSAS Integration Project
-------------------------

There is a desire to incorporate McSAS into SasView as another optimization tool for the users without having to install and run a separate package. From the development and maintenance perspective this should also simplify keeping all the features working and updated in a consistent manner.

McSAS fits data using an MC algorithm to extract a parameter distribution. For example for a system of spheres, it will return a distribution of sphere sizes with minimal a priori information. As such it most resembles an optimizer in SasView which optimized the center and polydispersity of a parameter. The integration thus probably should involve changing the optimization framework in SasView to allow a different optimization engine per FitPage and provide McSAS as an optimizer. Care needs to be taken with how the parameters are presented in this case as McSAS always optimizes scale and background and otherwise always fits a polydispersity — so there may need to be a switching of GUI for parameter set ups. Finally the output needs to be fed back so that a fit can continue using a different optimizer but maintaining the McSAS distribution output as a fixed array polydispersity on that parameter. Of course the primary output of McSAS would be the plots of the distribution of the parameters which actually should use the underlying infrastructure created for ticket [SasView/sasview\#246](/SasView/sasview/issues/246) .

### Tasks

We can take a stepwise approach where each part could be worked on independently. For example number 2 and 4 would be useful independently of integrating or not McSAS.

1.  Get McSAS running as an optimizer within SasView
2.  Build infrastructure to plot distribution of a parameter
3.  Output McSAS "population" to work as an array distribution
4.  Change UI to allow separate optimizer choice in each fit page
5.  Refine UI for ease of use of McSAS fitting and switching between regular fitting vs McSAS fitting.

Tickets
-------

Milestone: SasView 4.2.0 (1 match)
----------------------------------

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
<th><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></th>
<th><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></th>
<th><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></th>
<th><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></th>
<th><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1209">SasView/sasview#1209</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/1209">more problems with math in plugins</a></td>
<td>pkienzle</td>
<td>butler</td>
</tr>
<tr class="even">
<td><h2 id="milestone-sasview-4.2.1-1-match">Milestone: SasView 4.2.1 (1 match)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1236">SasView/sasview#1236</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/1236">Incorrect (and confusing) presentation of dQ from data in instrumental smearing section</a></td>
<td>GitHub &lt;noreply@github.com&gt;</td>
<td>butler</td>
</tr>
<tr class="odd">
<td><h2 id="milestone-sasview-5.0.0-2-matches">Milestone: SasView 5.0.0 (2 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1218">SasView/sasview#1218</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1218">python old buffer interface deprecated in python 3</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasmodels/issues/186">SasView/sasmodels#186</a></td>
<td></td>
<td><a href="/SasView/sasmodels/issues/186">Expose volume calculation in SasModels</a></td>
<td>pkienzle</td>
<td>toqduj</td>
</tr>
<tr class="odd">
<td><h2 id="milestone-sasview-4.3.0-7-matches">Milestone: SasView 4.3.0 (7 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1259">SasView/sasview#1259</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1259">parallelize polydispersity loops</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1253">SasView/sasview#1253</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1253">Add warning to smearing sizer in fitpage when dq is too large</a></td>
<td></td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1249">SasView/sasview#1249</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/1249">log scale 2D data with zeros and negative values not plotted correctly</a></td>
<td>GitHub &lt;noreply@github.com&gt;</td>
<td>pkienzle</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1248">SasView/sasview#1248</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1248">custom_config.py and categories.json are overwriten when running from run.py</a></td>
<td></td>
<td>wojciech</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1237">SasView/sasview#1237</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1237">don't create .pyc files in ~/.sasview</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1222">SasView/sasview#1222</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1222">be_polyelectrolyte model needs proper validation check</a></td>
<td></td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1207">SasView/sasview#1207</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1207">Limit of core_shell_cylinder should be exactly the same as hollow_cylinder</a></td>
<td></td>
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
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1289">SasView/sasview#1289</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1289">Add McSAS as optimizer</a></td>
<td>ibressler</td>
<td>ibressler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1288">SasView/sasview#1288</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1288">build fitting options from optimizer defaults automatically</a></td>
<td>ibressler</td>
<td>ibressler</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1287">SasView/sasview#1287</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1287">abstract optimizer handling</a></td>
<td>ibressler</td>
<td>ibressler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasmodels/issues/187">SasView/sasmodels#187</a></td>
<td></td>
<td><a href="/SasView/sasmodels/issues/187">Allow &quot;polydispersity&quot; to be defined by series/sets of uncorrelated, discrete points</a></td>
<td></td>
<td>toqduj</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/246">SasView/sasview#246</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/246">Ability to plot the distribution functions from polydispersity</a></td>
<td></td>
<td>ajjackson</td>
</tr>
<tr class="odd">
<td><h2 id="milestone-sasview-next-release-1-1-match">Milestone: SasView Next Release +1 (1 match)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1213">SasView/sasview#1213</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1213">array distribution not respecting hard limits on parameter</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="even">
<td><h2 id="milestone-sasmodels-1.0-1-match">Milestone: sasmodels 1.0 (1 match)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1227">SasView/sasview#1227</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1227">improve implementation of Si and JN</a></td>
<td></td>
<td>pkienzle</td>
</tr>
</tbody>
</table>
