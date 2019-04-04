Beta Approximation Work Package
-------------------------------

Incorporation of the \'Beta Approximation\' or \'Beta Correction\' for S(Q) has long been identified as an important, yet often ignored, correction in model fitting. However, implementing it in SasView is non-trivial.

As of Summer 2018 we are starting to lay the groundwork, with the help of two vacation students, one in the US and one in the UK.

They will approach the implementation from both the bottom-up (changing the code kernel to compute amplitudes instead of intensities, etc) and the top-down (the UI, model parameterisation, choice of effective radius, etc).

As part of the implementation process, computations from SasView are also being validated against those from SASfit, FISH and Matlab.

### Tasks

-   Understand exactly what the Beta Approximation calculation requires
-   Figure out how the SasView \'middle layer\' needs to change to implement the Beta Approximation calculation
-   Decide how best to redesign the UI to allow a User to make use of the Beta Approximation calculation
-   Decide how best to implement the Effective Radius (ER) of interaction in S(Q) calculations (may involve an overhaul of constraints in SasView)
-   Provide unit tests
-   Provide documentation

### Guiding References

-   *Analysis of small angle neutron scattering spectra from polydisperse interacting colloids.* M Kotlarchyk & S‐H Chen. *Journal of Chemical Physics* 79, 2461 (1983) ​https://doi.org/10.1063/1.446055
-   *A critical examination of the decoupling approximation for small-angle scattering from hard ellipsoids of revolution.* DG Greene, DV Ferraro, AM Lenhoff & NJ Wagner. *Journal of Applied Crystallography* 49, 1734 (2016) ​https://doi.org/10.1107/S1600576716012929
-   *SANS from concentrated dispersion.* S Kline. *NCNR Summer School. Neutron Small Angle Scattering and Reflectometry from Submicron Structures* . June 5 - 9, (2000) ​https://www.ncnr.nist.gov/programs/sans/pdf/sans\_conc\_disp.pdf

Contributors
------------

-   Paul Kienzle & Greg Suczewski (student)
-   Richard Heenan & Torin Cooper-Bennun (student)
-   Yun Liu

<!-- -->

-   Paul Butler
-   Wojtek Potrzebowski
-   William Heller
-   Steve King

Tickets
-------

Milestone: SasView 5.0.0 (7 matches)
------------------------------------

<table><colgroup><col style="width: 20%" /><col style="width: 20%" /><col style="width: 20%" /><col style="width: 20%" /><col style="width: 20%" /></colgroup><thead><tr class="header"><th><span>Ticket</span></th><th><span>Resolution</span></th><th><span>Summary</span></th><th><span>Owner</span></th><th><span>Reporter</span></th></tr></thead><tbody><tr class="odd"><td><span>SasView/sasview#1190</span></td><td></td><td><span>qt5 - Separate composition of mixture models in GUI</span></td><td>tcbennun</td><td>tcbennun</td></tr><tr class="even"><td><span>SasView/sasview#1177</span></td><td>fixed</td><td><span>QT5 GUI - rename FitPage0 to Fitpage1 or rename M1 to M0</span></td><td>richardh</td><td>richardh</td></tr><tr class="odd"><td><span>SasView/sasview#1176</span></td><td></td><td><span>QT GUI - complex constraints (master ticket)</span></td><td>tcbennun</td><td>tcbennun</td></tr><tr class="even"><td><span>SasView/sasview#1171</span></td><td>fixed</td><td><span>QT GUI - cannot fit any S(Q) params if using P(Q)S(Q) model</span></td><td></td><td>tcbennun</td></tr><tr class="odd"><td><span>SasView/sasview#1163</span></td><td>duplicate</td><td><span>external calls to sasmodels needing beta(Q)</span></td><td>richardh</td><td>richardh</td></tr><tr class="even"><td><span>SasView/sasview#1161</span></td><td></td><td><span>qt5 user level, changes to model tab</span></td><td>tcbennun</td><td>richardh</td></tr><tr class="odd"><td><span>SasView/sasview#1160</span></td><td>wontfix</td><td><span>qt5 user level S(Q) tab</span></td><td></td><td>richardh</td></tr><tr class="even"><td><h2 id="milestone-sasview-next-release-1-14-matches">Milestone: SasView Next Release +1 (14 matches)</h2></td><td></td><td></td><td></td><td></td></tr><tr class="odd"><td><span>Ticket</span></td><td><span>Resolution</span></td><td><span>Summary</span></td><td><span>Owner</span></td><td><span>Reporter</span></td></tr><tr class="even"><td><span>SasView/sasview#1194</span></td><td></td><td><span>Separate composition of mixture models in GUI</span></td><td></td><td>tcbennun</td></tr><tr class="odd"><td><span>SasView/sasmodels#182</span></td><td></td><td><span>Passing additional computed, non-fitting, parameter values back from models</span></td><td>richardh</td><td>richardh</td></tr><tr class="even"><td><span>SasView/sasview#1164</span></td><td></td><td><span>General documentation for beta(Q) modification of S(Q)</span></td><td>richardh</td><td>richardh</td></tr><tr class="odd"><td><span>SasView/sasview#1162</span></td><td>fixed</td><td><span>qt5 user level Data window</span></td><td></td><td>richardh</td></tr><tr class="even"><td><span>SasView/sasview#1159</span></td><td>fixed</td><td><span>qt5 gui - model parameter table not displaying well in Windows</span></td><td>tcbennun</td><td>richardh</td></tr><tr class="odd"><td><span>SasView/sasview#1158</span></td><td>wontfix</td><td><span>qt5 gui - constraints not working?</span></td><td>richardh</td><td>richardh</td></tr><tr class="even"><td><span>SasView/sasview#1120</span></td><td></td><td><span>Check the parameter names for complex mixture models</span></td><td></td><td>pkienzle</td></tr><tr class="odd"><td><span>SasView/sasmodels#168</span></td><td></td><td><span>Need unit tests for combined models P(Q)S(Q) etc</span></td><td>awashington</td><td>awashington</td></tr><tr class="even"><td><span>SasView/sasmodels#158</span></td><td></td><td><span>allow mixtures with some components being P*S</span></td><td></td><td>pkienzle</td></tr><tr class="odd"><td><span>SasView/sasview#888</span></td><td></td><td><span>let the user set effective radius in P(Q)*S(Q)</span></td><td></td><td>pkienzle</td></tr><tr class="even"><td><span>SasView/sasview#862</span></td><td>wontfix</td><td><span>Consider enhanced fitting constraints</span></td><td></td><td>richardh</td></tr><tr class="odd"><td><span>SasView/sasview#719</span></td><td></td><td><span>Refactor sum/product model</span></td><td></td><td>pkienzle</td></tr><tr class="even"><td><span>SasView/sasview#621</span></td><td></td><td><span>Constraints should be relational operator not assignment operators</span></td><td></td><td>butler</td></tr><tr class="odd"><td><span>SasView/sasview#609</span></td><td></td><td><span>Add volume fraction explicitly in all relevant models</span></td><td></td><td>smk78</td></tr><tr class="even"><td><h2 id="milestone-sasmodels-1.0-5-matches">Milestone: sasmodels 1.0 (5 matches)</h2></td><td></td><td></td><td></td><td></td></tr><tr class="odd"><td><span>Ticket</span></td><td><span>Resolution</span></td><td><span>Summary</span></td><td><span>Owner</span></td><td><span>Reporter</span></td></tr><tr class="even"><td><span>SasView/sasmodels#192</span></td><td>fixed</td><td><span>beta approx branch doesn't support ER/VR tests</span></td><td>GitHub &lt;noreply@github.com&gt;</td><td>pkienzle</td></tr><tr class="odd"><td><span>SasView/sasmodels#191</span></td><td>fixed</td><td><span>default effective radius type</span></td><td>GitHub &lt;noreply@github.com&gt;</td><td>pkienzle</td></tr><tr class="even"><td><span>SasView/sasmodels#181</span></td><td></td><td><span>validation of beta(Q) and other calculations against external code</span></td><td></td><td>richardh</td></tr><tr class="odd"><td><span>SasView/sasmodels#180</span></td><td></td><td><span>beta(Q) approx models to edit</span></td><td>richardh</td><td>richardh</td></tr><tr class="even"><td><span>SasView/sasmodels#104</span></td><td></td><td><span>adding support for F(Q) in sasmodels</span></td><td>wojciech</td><td>butler</td></tr><tr class="odd"><td><h2 id="milestone-sasmodels-next-release-1-2-matches">Milestone: sasmodels Next Release +1 (2 matches)</h2></td><td></td><td></td><td></td><td></td></tr><tr class="even"><td><span>Ticket</span></td><td><span>Resolution</span></td><td><span>Summary</span></td><td><span>Owner</span></td><td><span>Reporter</span></td></tr><tr class="odd"><td><span>SasView/None#None</span></td><td></td><td><span>middle level - sort out P(Q)S(Q) including beta(Q)</span></td><td>richardh</td><td>richardh</td></tr><tr class="even"><td><span>SasView/sasmodels#173</span></td><td></td><td><span>improve structure factor calculations with beta approximation</span></td><td></td><td>pkienzle</td></tr></tbody></table>
