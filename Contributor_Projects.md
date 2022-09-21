## Current Unclaimed Enhancement Projects

There are many places a code developer can contribute. For people with limited skills or even just new to SasView, a good place to start are the issues on Github labelled ["Good First Issue"](https://github.com/SasView/sasview/labels/Good%20First%20Issue).  Beyond that there are a large number of issues, in both the _sasview _AND _sasmodels _repositories (as well as some in other repos), many of which are bugs in need of fixing.  There are also a number of ["Enhancement"](https://github.com/SasView/sasview/labels/Enhancement) issues (aka Feature Requests).

Here we have collected a some of the latter into a few small projects that would be appropriate as short term (a few weeks to a few months) projects, for example, for a summer intern/vacation student. They could also be of interest for anyone who feels like they would like to work on an actual feature rather than a bug and do not have a particularly pressing project of their own. But this list is by no means exhaustive.
 
* Refactor plot transforms (Guinier, Porod, Kratky, Holtzer, etc)
  * The transform should apply to the whole plot not just the current data on the plot. In particular, a plot used for fits should also transform the fit curve.
  * This should probably live in the plotting section of the code and be general to every plot?
  * Probably need a better nomenclature?
  * Should this be separated out from the linearized fitting?
* Collect all plots related to one type of analysis (e.g. fit plot, residuals, goodness of fit plots, and distribution plots) into a single tabbed structure.
  * Scaling (log/linear) should probably be independent to each tab?
* Add weighting options beyond I and Sqrt(I), for example, to include I*Q^n.
  * Ideally this should not be used if we have a better handle on true uncertainties and are using correct models, but is is currently not infrequently used as a “fudge factor” to mitigate these errors.
* Refactor sasmodels to allow for non-centrosymmetric particle models.
