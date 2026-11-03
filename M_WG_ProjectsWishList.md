### sasmodels Wish List Page
* GUI - Remove Sasmodels shim from SasView
* refactor for better GPU/CPU performance (Perhaps using pytorch or numba? [#616](https://github.com/SasView/sasmodels/issues/616))
  * This will let us drop tccbox from the dependencies
  * Alternatively, supply minimal headers so tccbox can run on mac/linux [#500](https://github.com/SasView/sasmodels/issues/500)
* sasmodels changes/upgrades 
  * Add Qz correctly (relies on sasdata refactor including that properly) [#514](https://github.com/SasView/sasmodels/issues/514)
  * Add 1D oriented models (or ability to fit 1D cuts of an anisotropic 2D data set)
    * Note: Oriented USANS (2D anisotropy with slit resolution applied) exists https://github.com/SasView/sasmodels/blob/master/example/oriented_usans.py
https://github.com/SasView/sasmodels/blob/7d1a1560ebb95c8b5d15a1ae72ead473993ca635/sasmodels/resolution2d.py#L177-L236
  * Multiple scattering [#246](https://github.com/SasView/sasmodels/issues/246)
  * Built in support for complex numbers in models to facilitate non centrosymmetric models as well as a new way to build models from components using the full complex representation of the amplitudes. See for example "A general core shell model [#696](https://github.com/SasView/sasmodels/issues/696)
  * Normalize Vol fraction/scale handling [#232](https://github.com/SasView/sasmodels/issues/232) [#219](https://github.com/SasView/sasmodels/issues/219) [#720](https://github.com/SasView/sasmodels/issues/720)
  * Support proper MASKing for 1D - note this may affect how resolution is calculated
  * Support for complex numbers in F(Q) (all 3 directions F(Qx,Qy,Qz))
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
    * Provide for oriented SQ in 2D. -- See Nicolas under development https://github.com/nicoratel/debye3d and https://github.com/nicoratel/debye3d/blob/main/examples/debye3D_spherical_particles.ipynb
    * Provide the ability to provide precalculated terms outside of any Q or polydispersity loops, or allow use of master curves?
  * Full support for python models (incl. magnetism, orientational dispersion, including 2D)[#247](https://github.com/SasView/sasmodels/issues/247)
    * 2D slit resolution (takes 2D and integrates over slit) exits in explore
  * Direct support for composite models [#235](https://github.com/SasView/sasmodels/issues/235)
    * Parameters for different models separated in the GUI
    * Composition saved in the project file
    * No plugin model needed --- the project file can be shared
  * Other as identified
* GUI - allow fitting on data operations
* GUI - plot final SLD profile (or FT amplitude?)
* GUI - Advertise marketplace in the fitting window
* GUI - Make plugin model documentation render the same as built in models [#761](https://github.com/SasView/sasmodels/issues/761)
* GUI - Constrained fitting
* Provide validation tools (particularly since AI is being used more and more) - also important for moving from marketplace to core
  * Help with checking documentation matches code, tests and docs meet specs before moving to core
  * Validating results? How?
* Marketplace refactor?
  * Integrate documentation properly so it does not get uploaded separately [#16](https://github.com/SasView/sasmodel-marketplace/issues/16)
  * Add version control and version field to models (i.e. for upgrades or bug fixes) [#85](https://github.com/SasView/sasmodel-marketplace/issues/85)
  * Add field for which versions of sasmodels the models are compatible with - should be backed by tests [#86](https://github.com/SasView/sasmodel-marketplace/issues/86)
  * Re-work categories handling - enable add category groupings other than model class, such as distribution or built-in/contributed. Update landing page to provide filtering view? [#20](https://github.com/SasView/sasmodel-marketplace/issues/20) - updated old ticket to include new requirements.
* Based on the discussion at the meeting:
  * Resolution handling ... needs function from ESS as example
  * Generalised graded model interfaces - could be treated as "roughness" or debye-waller factor approach - needs careful thought to avoid "abuse".
  * Mixture models - enable "on-the-fly" mixture models rather than having to write one explicitly? possible issue already noted - [#235](https://github.com/SasView/sasmodels/issues/235)
  * GUI : simplified GUI for constrained simultaneous fitting of contrast series [#4172](https://github.com/SasView/sasview/issues/4172)
  * Model-marketplace : consider having ability of SasView to pull contributed models directly from the marketplace / have a marketplace UI in SasView to improve discoverability.[#4173](https://github.com/SasView/sasview/issues/4173)

* The existing issues should be mined for immediate actions (or for removal as obsolete, done, or won’t do)
  * 221 issues in [sasmodels](https://github.com/SasView/sasmodels/issues)
  * 16 issues in [model-marketplace](https://github.com/SasView/sasmodel-marketplace/issues)
  * assign priorities to the existing issues





