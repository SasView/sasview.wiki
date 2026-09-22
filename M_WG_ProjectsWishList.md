### sasmodels Wish List Page
* GUI - Remove Sasmodels shim from SasView
* refactor for better GPU/CPU performance (Perhaps using pytorch?)
* sasmodels changes/upgrades 
  * Add Qz correctly (relies on sasdata refactor including that properly)
  * normalize Vol fraction/scale handling
  * Refactor parameters (non-fittable but setable, derived parameters, etc)
    * what about the notion of multiplicity or "control" parameters?
  * Refactor integrations to be
    * User-settable number of integration terms
    * Plugins chosen by the caller (user)
    * Rewritten to be better parallelizable
  * Add/refactor S(Q)
    * Provide a locally monodisperse option
    * Provide the ability to provide precalculated terms outside of any Q or polydispersity loops, or allow use of master curves?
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
