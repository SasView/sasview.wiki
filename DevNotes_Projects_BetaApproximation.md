Beta Approximation Work Package
-------------------------------

Incorporation of the 'Beta Approximation' or 'Beta Correction' for S(Q) has long been identified as an important, yet often ignored, correction in model fitting. However, implementing it in SasView is non-trivial.

As of Summer 2018 we are starting to lay the groundwork, with the help of two vacation students, one in the US and one in the UK.

They will approach the implementation from both the bottom-up (changing the code kernel to compute amplitudes instead of intensities, etc) and the top-down (the UI, model parameterisation, choice of effective radius, etc).

As part of the implementation process, computations from SasView are also being validated against those from SASfit, FISH and Matlab.

### Tasks

-   Understand exactly what the Beta Approximation calculation requires
-   Figure out how the SasView 'middle layer' needs to change to implement the Beta Approximation calculation
-   Decide how best to redesign the UI to allow a User to make use of the Beta Approximation calculation
-   Decide how best to implement the Effective Radius (ER) of interaction in S(Q) calculations (may involve an overhaul of constraints in SasView)
-   Provide unit tests
-   Provide documentation

### Guiding References

-   *Analysis of small angle neutron scattering spectra from polydisperse interacting colloids.* M Kotlarchyk & S‐H Chen. *Journal of Chemical Physics* 79, 2461 (1983) [​https://doi.org/10.1063/1.446055](https://doi.org/10.1063/1.446055)
-   *A critical examination of the decoupling approximation for small-angle scattering from hard ellipsoids of revolution.* DG Greene, DV Ferraro, AM Lenhoff & NJ Wagner. *Journal of Applied Crystallography* 49, 1734 (2016) [​https://doi.org/10.1107/S1600576716012929](https://doi.org/10.1107/S1600576716012929)
-   *SANS from concentrated dispersion.* S Kline. *NCNR Summer School. Neutron Small Angle Scattering and Reflectometry from Submicron Structures* . June 5 - 9, (2000) [​https://www.ncnr.nist.gov/programs/sans/pdf/sans\_conc\_disp.pdf](https://www.ncnr.nist.gov/programs/sans/pdf/sans_conc_disp.pdf)

Contributors
------------

-   Paul Kienzle & Greg Suczewski (student)
-   Richard Heenan & Torin Cooper-Bennun (student)
-   Yun Liu
-   Grethe Jensen

<!-- -->

-   Paul Butler
-   Wojtek Potrzebowski
-   William Heller
-   Steve King

Tickets
-------

Milestone: SasView 5.0.0 (7 matches)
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
<th><a href="http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></th>
<th><a href="http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></th>
<th><a href="http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></th>
<th><a href="http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></th>
<th><a href="http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1190">SasView/sasview#1190</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1190">qt5 - Separate composition of mixture models in GUI</a></td>
<td>tcbennun</td>
<td>tcbennun</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1177">SasView/sasview#1177</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/1177">QT5 GUI - rename FitPage0 to Fitpage1 or rename M1 to M0</a></td>
<td>richardh</td>
<td>richardh</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1176">SasView/sasview#1176</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1176">QT GUI - complex constraints (master ticket)</a></td>
<td>tcbennun</td>
<td>tcbennun</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1171">SasView/sasview#1171</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/1171">QT GUI - cannot fit any S(Q) params if using P(Q)S(Q) model</a></td>
<td></td>
<td>tcbennun</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1163">SasView/sasview#1163</a></td>
<td>duplicate</td>
<td><a href="/SasView/sasview/issues/1163">external calls to sasmodels needing beta(Q)</a></td>
<td>richardh</td>
<td>richardh</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1161">SasView/sasview#1161</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1161">qt5 user level, changes to model tab</a></td>
<td>tcbennun</td>
<td>richardh</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1160">SasView/sasview#1160</a></td>
<td>wontfix</td>
<td><a href="/SasView/sasview/issues/1160">qt5 user level S(Q) tab</a></td>
<td></td>
<td>richardh</td>
</tr>
<tr class="even">
<td><h2 id="milestone-sasview-next-release-1-14-matches">Milestone: SasView Next Release +1 (14 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><a href="http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1194">SasView/sasview#1194</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1194">Separate composition of mixture models in GUI</a></td>
<td></td>
<td>tcbennun</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasmodels/issues/182">SasView/sasmodels#182</a></td>
<td></td>
<td><a href="/SasView/sasmodels/issues/182">Passing additional computed, non-fitting, parameter values back from models</a></td>
<td>richardh</td>
<td>richardh</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1164">SasView/sasview#1164</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1164">General documentation for beta(Q) modification of S(Q)</a></td>
<td>richardh</td>
<td>richardh</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1162">SasView/sasview#1162</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/1162">qt5 user level Data window</a></td>
<td></td>
<td>richardh</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1159">SasView/sasview#1159</a></td>
<td>fixed</td>
<td><a href="/SasView/sasview/issues/1159">qt5 gui - model parameter table not displaying well in Windows</a></td>
<td>tcbennun</td>
<td>richardh</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/1158">SasView/sasview#1158</a></td>
<td>wontfix</td>
<td><a href="/SasView/sasview/issues/1158">qt5 gui - constraints not working?</a></td>
<td>richardh</td>
<td>richardh</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/1120">SasView/sasview#1120</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/1120">Check the parameter names for complex mixture models</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasmodels/issues/168">SasView/sasmodels#168</a></td>
<td></td>
<td><a href="/SasView/sasmodels/issues/168">Need unit tests for combined models P(Q)S(Q) etc</a></td>
<td>awashington</td>
<td>awashington</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasmodels/issues/158">SasView/sasmodels#158</a></td>
<td></td>
<td><a href="/SasView/sasmodels/issues/158">allow mixtures with some components being P*S</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/888">SasView/sasview#888</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/888">let the user set effective radius in P(Q)*S(Q)</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/862">SasView/sasview#862</a></td>
<td>wontfix</td>
<td><a href="/SasView/sasview/issues/862">Consider enhanced fitting constraints</a></td>
<td></td>
<td>richardh</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/719">SasView/sasview#719</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/719">Refactor sum/product model</a></td>
<td></td>
<td>pkienzle</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasview/issues/621">SasView/sasview#621</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/621">Constraints should be relational operator not assignment operators</a></td>
<td></td>
<td>butler</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasview/issues/609">SasView/sasview#609</a></td>
<td></td>
<td><a href="/SasView/sasview/issues/609">Add volume fraction explicitly in all relevant models</a></td>
<td></td>
<td>smk78</td>
</tr>
<tr class="even">
<td><h2 id="milestone-sasmodels-1.0-5-matches">Milestone: sasmodels 1.0 (5 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><a href="http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="even">
<td><a href="/SasView/sasmodels/issues/192">SasView/sasmodels#192</a></td>
<td>fixed</td>
<td><a href="/SasView/sasmodels/issues/192">beta approx branch doesn't support ER/VR tests</a></td>
<td>GitHub &lt;noreply@github.com&gt;</td>
<td>pkienzle</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasmodels/issues/191">SasView/sasmodels#191</a></td>
<td>fixed</td>
<td><a href="/SasView/sasmodels/issues/191">default effective radius type</a></td>
<td>GitHub &lt;noreply@github.com&gt;</td>
<td>pkienzle</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasmodels/issues/181">SasView/sasmodels#181</a></td>
<td></td>
<td><a href="/SasView/sasmodels/issues/181">validation of beta(Q) and other calculations against external code</a></td>
<td></td>
<td>richardh</td>
</tr>
<tr class="odd">
<td><a href="/SasView/sasmodels/issues/180">SasView/sasmodels#180</a></td>
<td></td>
<td><a href="/SasView/sasmodels/issues/180">beta(Q) approx models to edit</a></td>
<td>richardh</td>
<td>richardh</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasmodels/issues/104">SasView/sasmodels#104</a></td>
<td></td>
<td><a href="/SasView/sasmodels/issues/104">adding support for F(Q) in sasmodels</a></td>
<td>wojciech</td>
<td>butler</td>
</tr>
<tr class="odd">
<td><h2 id="milestone-sasmodels-next-release-1-2-matches">Milestone: sasmodels Next Release +1 (2 matches)</h2></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><a href="http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id" title="Sort by Ticket (ascending)">Ticket</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution" title="Sort by Resolution (ascending)">Resolution</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary" title="Sort by Summary (ascending)">Summary</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner" title="Sort by Owner (ascending)">Owner</a></td>
<td><a href="http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&amp;group=milestone&amp;max=0&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter" title="Sort by Reporter (ascending)">Reporter</a></td>
</tr>
<tr class="odd">
<td><a href="/SasView/None/issues/None">SasView/None#None</a></td>
<td></td>
<td><a href="/SasView/None/issues/None">middle level - sort out P(Q)S(Q) including beta(Q)</a></td>
<td>richardh</td>
<td>richardh</td>
</tr>
<tr class="even">
<td><a href="/SasView/sasmodels/issues/173">SasView/sasmodels#173</a></td>
<td></td>
<td><a href="/SasView/sasmodels/issues/173">improve structure factor calculations with beta approximation</a></td>
<td></td>
<td>pkienzle</td>
</tr>
</tbody>
</table>
