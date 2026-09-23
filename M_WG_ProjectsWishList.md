### sasmodels Wish List Page
* GUI - Remove Sasmodels shim from SasView
* refactor for better GPU/CPU performance (Perhaps using pytorch or numba [#616](https://github.com/SasView/sasmodels/issues/616)?)
  * This will let us drop tccbox from the dependencies
  * Alternatively, supply minimal headers so tccbox can run on mac/linux [#500](https://github.com/SasView/sasmodels/issues/500)
* sasmodels changes/upgrades 
  * Add Qz correctly (relies on sasdata refactor including that properly) [#514](https://github.com/SasView/sasmodels/issues/514)
  * Normalize Vol fraction/scale handling
  * Refactor parameters (non-fittable but setable [#266](https://github.com/SasView/sasmodels/issues/266), derived parameters, etc)
    * what about the notion of multiplicity or "control" parameters?
    * return intermediate and derived values and vectors from the calculation
  * Better support for model variants [#215](https://github.com/SasView/sasmodels/issues/215)
    * Models have natural variants such as radius_major-radius_minor vs radius-aspect vs volume-aspect
    * Build the variants into the model?
    * Hackish support via reparameterize --- better GUI support?
  * Refactor integrations to be
    * User-settable number of integration terms [#712](https://github.com/SasView/sasmodels/issues/712)
    * Plugins chosen by the caller (user)
    * Rewritten to be better parallelizable
  * Add/refactor S(Q)
    * Provide a locally monodisperse option [#206](https://github.com/SasView/sasmodels/issues/206)
    * Provide the ability to provide precalculated terms outside of any Q or polydispersity loops, or allow use of master curves?
  * Full support for python models (incl. magnetism, orientational dispersion) [#247](https://github.com/SasView/sasmodels/issues/247)
  * Direct support for composite models [#235](https://github.com/SasView/sasmodels/issues/235)
    * Parameters for different models separated in the GUI
    * Composition saved in the project file
    * No plugin model needed --- the project file can be shared
  * GUI - allow fitting on data operations
  * GUI - plot final SLD profile (or FT amplitude?)
  * Other as identified
* Make plugin model documentation render the same as built in models (SasGUI work)
* Marketplace refactor?
  * Integrate documentation properly so it does not get uploaded separately
  * Add version control to models (i.e. for upgrades or bug fixes)
  * Add fields for newer versions of a model, for which versions of sasmodels the models work/no longer work etc.
  * Possibly add new categories such as distribution - kept in a separate section but also version controlled etc.
  * Etc 
* Other as identified
  * The existing issues should be mined for immediate actions (or for removal as obsolete, done, or won’t do)
    * 221 issues in [sasmodels](https://github.com/SasView/sasmodels/issues)
    * 16 issues in [model-marketplace](https://github.com/SasView/sasmodel-marketplace/issues)
    * assign priorities to the existing issues
