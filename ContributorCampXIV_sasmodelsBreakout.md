## NOTES from Breakout Group discussing needs for sasmodels
#### In attendance:
* Paul Butler
* Stefan Hricov
* Jan Scov Pedersen
* Miguel Gonzales
* Marianne Imperor
* Paul Grosskopf
* Sara Mokhtari
* Kristian Lytje
* Neelima Paul

#### Discussion
The discussion was fairly wide ranging from the marketplace and how/when/what to move from the marketplace to sasmodels, to sasmodels infrastructure issues. Key actionable items that came out of the discussion are listed below.

#### TASKS
* SasView/sasmodels/sasdata **must** provide and work with full 3D Q vector.
  * see discussion at: issue [#3727](https://github.com/SasView/sasview/issues/3727)
* 1D models are 3D rotationally averaged (USANS may be an exception to consider). "2D" models however are all really 3D models as Qz becomes finite as soon as Qx and/or Qz become finite. Thus 2D models should all handle 3D Q vectors.
* Implementing a "form free" Gaussian deconvolution (rho(r) vs P(r)) algorithm for centro symmetric structures would be nice
  * QUESTION: is this a sasmodels algorithm or a sascalc one?
  * USEFUL REFERENCES:
    * : Oliveira, C. L., Gerbelli, B. B., Silva, E. R., Nallet, F., Navailles, L., Oliveira, E. A., & Pedersen, J. S. (2012). Gaussian deconvolution: a useful method for a form-free modeling of scattering data from mono-and multilayered planar systems. Applied Crystallography, 45(6), 1278-1286
    * Keidel, R., Ghavami, A., Lugo, D. M., Lotze, G., Virtanen, O., Beumers, P., ... & Richtering, W. (2018). Time-resolved structural evolution during the collapse of responsive hydrogels: The microgel-to-particle transition. Science advances, 4(4), eaao7086
    * Pedersen, J. S., & Hamley, I. W. (1994). Analysis of neutron and X-ray reflectivity data. II. Constrained least-squares methods. Applied Crystallography, 27(1), 36-49
* sasmodels should provide the ability to provide precalculated items that are outside loops or use master curves
* Upgrades to how model parameters are handled
  * Provide access to Fitable vs not fitable but setable by the end user - e.g. physical parameters
  * Provide easy access to derived parameter (i.e. calculated within the model and returned as derived parameters) 
  * What are control parameters and can they be used for above? Replaced? Added to? Etc?
  * Regarding ticket requesting integer parameters, it is not clear they are really needed. Certainly should be at the bottom of any priority list.
* Fitting upgrades (SasView GUI issue)
  * Allow fitting directly to data operations. For example fit any curve as a linear combination of two experimental curves. Useful in different contexts like a mixture of A and B particles changing upon time. Or a folding/unfolding process for a protein in solution. Something like (lambda)*Ia_exp+(1-lambda)*Ib_exp, where lambda is the only fiting parameter, between 0 and 1.
 Or (data1 - f * data2) where data 2 might be an experimental background data.
can we use dataops? It is when the signal is a linear combination of two components. 

  * Plot SLD profile … or a FT of amplitudes? of fits .. for all models...
* Integration interface improvements
  * Expose more integration options to end users (number of points and maybe choice of type of integral) 
  * Provide warnings in cases where integration may have issues? For example for very anisotropic parameters sets?
* SQ additions
  * Fractal should be an SQ straight up. NOTE: an issue already exists, as does code for it somewhere. Main question is how to handle backward compatibility.
  * Need to provide aggregate SQ
    * Linear
    * Power law
    * Random flight
    * Compact
  * Need to add Locally Monodisperse Approximation
![MunichCampNotes1jpg](https://github.com/user-attachments/assets/f97fc90c-769d-4e44-8379-8a21a8ee31b7)
![MunichCampNotes2](https://github.com/user-attachments/assets/37f97fe3-5c17-45ec-ac75-99d4a1173dc3)
