Code Camp IX Future and Roadmap Discussion
==========================================

* Brief reminder of SasView history, background and overall status - *Butler*
* Presentation of Roadmap aspirations for mid 2019 - *Butler*
* Status of progress against Roadmap
    -   Status of 5.0 and transition from SINE2020 to community - *Wojciech*
    -   Developing community interactions
        -   Welcoming new contributors - *Jackson*
        -   New website and cleanup of twitter feed - *Jackson*
        -   e-learning - *King*
        -   Future code camps vs boot camps - *Wojciech*
    -   SasView paper, DOIs and publication tracking - *Jackson*
    -   Headless operation - *Wojciech*
    -   Infrastructure work - moving fully to github - *Ricardo*
    -   From Tuesday Discussion (on Roadmap for next cycle)
        -   Model reparameterization
        -   1D oriented models
        -   Crystal structures (a la scatter)
        -   Beta approximation, Amplitudes and more complex structure factors
        -   Different integration methods
-   Presentation of Current Priorities as set out on Roadmap - *Butler*
-   DISCUSS

Comments and Discussion
=======================
There were 22 attendees at the discussion, including 9 non-codecamp

-   There is big need for user training
    -   Narayanan: Really is very intuitive and easy to use and developers should be commended.
    -   King: the software caters to a broad range of users from those who write their own analysis scripts to those who don\'t know what to do with a data set. Thus a variety of good training tools is required to support this variety of users.
-   Naryanan: ASAXS remains a very limited target audience so maybe should not be a priority.
-   Naryanan: Kinetic expts require large batch processing. Dynamics at low-q?
-   Trevor: The old CCP-13 fibre diffraction tools have not been maintained for a long time and are now unusable.  This seems like a big loss to the community. It is probably outside the wheelhouse of SasView but could the framework be used to provide a new UI for that community?
    -   **ACTION:** SK to follow up with Trevor on Monday
-   Steve:  how much is FIT2D still used? 
    -   Answer: if you look at publications, it seems like a lot (but not necessarily at ESRF)! 
    -   Issue is whether SasView should try to support FIT2D formats, or FIT2D support, say, NXcanSAS?
    -   Jerome: Would like more info.
        -   **ACTION:** SK send Jerome links to NXcanSAS?
-   Adrian: relating orientation axes to experiments is non trivial.  There is a real need for a more advanced training course on how to use the sophisticated tools in SasView.
    -   Easiest to do when teaching scattering courses and trying to fit real data.
    -   That is already being done at several facilities but problem is that they always end up being simple 
    -   In principle all agree that training on tool with real data at a regular school would be best but might not be feasible.
-   Giovanna: Simultaneous fitting of data from different techniques would be really useful.  In particular SAXS, SANS and IR for example
    -   Paul, Steve, and others: SasView can already do that in principle (and **has** done it for SAXS and SANS) the big problem lies in how handle the weighting of the various curves and obtain meaningful uncertainties on the final parameters.
    -   Lionel: Paul Kienzle has suggested using fudging the weights on the point in computing the ChiSq.  Has talked to S. Gudrinin and seems like that is essentially the correct direction to approach the problem.
    -   Would be good to look at providing easy access to other weighting schemes within the SasView UI

Summary of Changes Needed
-------------------------
At this point it appears that only minor adjustments to the Roadmap need to be made this time.  From this discussion, we should move ASAXS further into future (there was nobody offering to work on it anyway) and emphasize somehow correlative analysis issues as well as training.  Maybe say something about adding worklows to the UI for constrained batch fitting but should see what 5.0 does already first. Changes to Headless and Beta to match current status will also be required.