### INTRODUCTION/MOTIVATION
Analytical models and the fitting of data with said models has long been the heart of how SasView has been used. Thus the sasmodels code was extremely well written early on and separated into its own package with its own repository. The unintended consequence has been that maintenance, development and in particular upgrades has been severely neglected with most time and resources focused on the “main” sasview package (sascalc and gui).

### BACKGROUND
Analytical models were at the core of the early SansView which became SasView. An early project moved to develop a plugin model architecture that treated all models, internal or “external” as equal citizens. This had several advantages:
* Easy (ish) to write a model - most of the heavy lifting is done by the core architecture (kernels).
* Anybody can contribute a model to the core since all models are the same
* New models can be easily distributed

Around the same time as the sasmodels structure was conceived, a full refactor from the early code to completely separate the GUI from the calculations was undertaken as the next step in the evolution of a robust maintainable and extensible project.
Because the sasmodels package was already being used by other downstream projects and was also developed quite independently of the GUI, it naturally became the first package to be fully separated. The choice to move it into its own separate repo may or may not have been the best choice.

### PURPOSE
By creating a working group to focus on sasmodels needs we hope to address this serious deficiency. As such the work can be initially divided into two categories: Immediate issues that need addressing, and a longer-term commitment of staying on top of new issues and ideas as they arise, suggesting relevant ADRs as appropriate, providing guidance to people interested in contributing to sasmodels, and meeting to review (pull) requests


**Long-term scope (standing committee/Working group):**
* Propose what models should be part of the distribution and what not or other ideas? (an ADR)
* Propose process for moving from marketplace to distribution (an ADR)
* Manage the model marketplace (and/or other dissemination tools)
* Meet regularly to Propose and discuss changes to sasmodels infrastructure as needed
* Meet regularly to discuss proposed moves from marketplace as they arise
* Identify and deploy resources to achieve the above aims.

[**Immediate refactoring projects**](M_WG_ProjectsWishList)

### Meeting Agendas:
* [Initial Meeting](DevNotes_M_WG_Initial)