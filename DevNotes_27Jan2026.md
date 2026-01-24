
## General updates (roundtable)

* Paul Sharp has joined SasView Leadership team
* Generic Scattering Calculator redesign working group: Jan 29 meeting moved to Feb 13th
* Refactoring project quarterly hackathons — update (Jeff) 
* Neutron GRC (Barcelona, April) — update (Yun) (
* Brief technical meeting report (Jeff?)
  * [ ] mac Intel support: still aiming to drop by end of year? Jeff + Ursula to check with Lionel 
  * [ ] Move to Python 3.14 soon for testing?
* Major project updates
  * Refactoring Project: roadmap highlights / blockers since last call 

---

## Next contributor camp 

* Venue scouting: Prague / Paris (SOLEIL or LPS Orsay) / ILL ([GitHub][1])

  * Marianne: check SOLEIL willingness/interest ([GitHub][1])
  * Paul G. + Ursula: verify ILL hosting option ([GitHub][1])
* Any other venues to add?
* Next step: once potential hosts identified, send a location poll

---

## Releases

* Latest stable: **SasView 6.1.2** (released Dec 17, 2025) — any post-release issues to prioritize? 
* 6.1.3 track: **6.1.3a1 pre-release** exists (Dec 18, 2025); nightly builds ongoing — what’s left for 6.1.3 final + target date? 
* Dependency versions sanity-check (6.1.2/6.1.3a1 built with sasmodels 1.0.12, sasdata 0.11.0, bumps 1.0.2)

---

## Pull requests triage

### SasView/sasview (21 open PRs)

**Merge candidates (approved review: 4)**

* [ ] SasView/sasview#3844 — Better stability of save/load of OMF files
* [ ] SasView/sasview#3843 — save download due to poor IO connection?
* [ ] SasView/sasview#3833 — Generalize Corfunc Slider
* [ ] SasView/sasview#3761 — Fixes for DOS’s in running view (**Draft**)

**Changes requested (3)**

* [ ] SasView/sasview#3842 — Add Pixi config file + setup automated versioning
* [ ] SasView/sasview#2782 — Interpolation for operations (**Draft; long-running**)
* [ ] SasView/sasview#2315 — Auto-plot data sent to fitting (**Draft; long-running**)

**Needs review (14)** ([GitHub][4])

* [ ] SasView/sasview#3849 — Add “Help” context menu item to open online docs
* [ ] SasView/sasview#3848 — Implemented horizontal resize
* [ ] SasView/sasview#3847 — Remove QtWebEngine; use system browser (**Draft**)
* [ ] SasView/sasview#3846 — Modify truthiness check
* [ ] SasView/sasview#3845 — #3839: fixed handling of `None` for `logic.kernel_module`
* [ ] SasView/sasview#3835 — Add uncertainties to Invariant inputs
* [ ] SasView/sasview#3832 — Angularly replicated “symmetric” slicers
* [ ] SasView/sasview#3790 — Slider option for parameters
* [ ] SasView/sasview#3786 — Support for SAXS fitting (v2)
* [ ] SasView/sasview#3777 — Implement event mediator (**Draft**)
* [ ] SasView/sasview#3456 — Test PDF viewing (**Draft**)
* [ ] SasView/sasview#3111 — Plotting refactor integration (**Draft**)
* [ ] SasView/sasview#3006 — Refactoring Branch (**Draft**)
* [ ] SasView/sasview#2940 — Plotting refactor (**Draft**)

**Triage prompts**

* [ ] Assign reviewers for the “opened Jan 24” batch (#3845–#3849).
* [ ] Stale draft sweep: decide **continue / convert to issue / close** for (#2940, #3006, #3111, #3456, #3777, #2315, #2782). ([GitHub][4])

---

### SasView/sasmodels (14 open PRs) ([GitHub][5])

**Merge candidates (approved review: 2)** ([GitHub][6])

* [ ] SasView/sasmodels#689 — Model for a mixture of two homopolymers (RPA case 0)
* [ ] SasView/sasmodels#533 — Fixed switched nomenclature for length and width

**Changes requested (2)** ([GitHub][7])

* [ ] SasView/sasmodels#536 — Oriented SESANS transform (**Draft; changes requested**)
* [ ] SasView/sasmodels#449 — WIP: spelling fixes in two_power_law (**Draft; changes requested**)

**Needs review (10)** ([GitHub][8])

* [ ] SasView/sasmodels#694 — Add wavemodel as build dependency
* [ ] SasView/sasmodels#676 — Update examples and plotters for bumps webview
* [ ] SasView/sasmodels#673 — Fix limits on angles and angular dispersity
* [ ] SasView/sasmodels#671 — Update orientation viewer
* [ ] SasView/sasmodels#665 — Send data mask from theory calculator into plotter
* [ ] SasView/sasmodels#658 — Simple adaptive integration
* [ ] SasView/sasmodels#651 — Allow sasmodels.compare to use bumps webview (no wx)
* [ ] SasView/sasmodels#608 — Better integration
* [ ] SasView/sasmodels#570 — Pure python Fq for beta approximation
* [ ] SasView/sasmodels#507 — Paracrystalline model simulation

**Triage prompts**

* [ ] Possible overlap/conflict: #658 vs #608 — decide preferred direction and closure/merge plan. ([GitHub][8])
* [ ] Old drafts with changes requested (#449/#536): close vs quick finish. ([GitHub][7])

---

### SasView/sasdata (7 open PRs) ([GitHub][9])

**Merge candidates (approved review: 1)** ([GitHub][10])

* [ ] SasView/sasdata#47 — Finishing the manipulations.py rewrite (opened Sep 17, 2023)

**Needs review (4)** ([GitHub][11])

* [ ] SasView/sasdata#185 — Perf: optimize string concatenation using `.join()` (opened Jan 24, 2026)
* [ ] SasView/sasdata#101 — 48 fractional binning (**Draft**)
* [ ] SasView/sasdata#79 — Refactoring Branch (**Draft**)
* [ ] SasView/sasdata#62 — Interpolations for data operations (**Draft**)

**No reviews / not yet in review-required bucket (2)** ([GitHub][12])

* [ ] SasView/sasdata#156 — Work on the SasData object definition (**Draft**)
* [ ] SasView/sasdata#106 — Sasview database (**Draft**)

**Triage prompts**

* [ ] #47: if it’s “good enough”, merge + follow up with smaller fixes? ([GitHub][10])
* [ ] Plan for long-running sasdata drafts (#62/#79/#101/#106/#156): continue vs archive/close. ([GitHub][12])

---

## ADRs ([GitHub][1])

* [ ] Finalized: Dependency Freezing (org discussion #3245)
* [ ] Sent to mailing list: Citing SasView and Parallel Projects (org discussion #3503) — updated proposal ready to send?
* [ ] Type hints (org discussion #3170) — revised proposal timeline?

---

## Help desk staffing

* [ ] Volunteers needed — who can cover the next 2 weeks? ([GitHub][1])

---

## AOB

* [ ] <!-- add items --> ([GitHub][1])

[1]: https://github.com/SasView/sasview/wiki/DevNotes_13Jan2026 "DevNotes_13Jan2026 · SasView/sasview Wiki · GitHub"
[2]: https://github.com/SasView/sasview/releases "Releases · SasView/sasview · GitHub"
[3]: https://github.com/SasView/sasview/pulls "Pull requests · SasView/sasview · GitHub"
[4]: https://github.com/SasView/sasview/pulls?q=is%3Apr+is%3Aopen+review%3Arequired "Pull requests · SasView/sasview · GitHub"
[5]: https://github.com/SasView/sasmodels/pulls "Pull requests · SasView/sasmodels · GitHub"
[6]: https://github.com/SasView/sasmodels/pulls?q=is%3Apr+is%3Aopen+review%3Aapproved "Pull requests · SasView/sasmodels · GitHub"
[7]: https://github.com/SasView/sasmodels/pulls?q=is%3Apr+is%3Aopen+review%3Achanges-requested "Pull requests · SasView/sasmodels · GitHub"
[8]: https://github.com/SasView/sasmodels/pulls?q=is%3Apr+is%3Aopen+review%3Arequired "Pull requests · SasView/sasmodels · GitHub"
[9]: https://github.com/SasView/sasdata/pulls "Pull requests · SasView/sasdata · GitHub"
[10]: https://github.com/SasView/sasdata/pulls?q=is%3Apr+is%3Aopen+review%3Aapproved "Pull requests · SasView/sasdata · GitHub"
[11]: https://github.com/SasView/sasdata/pulls?q=is%3Apr+is%3Aopen+review%3Arequired "Pull requests · SasView/sasdata · GitHub"
[12]: https://github.com/SasView/sasdata/pulls?q=is%3Apr+is%3Aopen+review%3Anone "Pull requests · SasView/sasdata · GitHub"
