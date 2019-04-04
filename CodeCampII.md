SasView Code Camp-II
====================

*(Last edited: 06-Apr-2014)*

\

**Introduction**

Code Camp-II was held at the ​Rutherford Appleton Laboratory (RAL), UK, home to ​ISIS & the ​Diamond Light Source . The Camp ran from the morning of Monday 31 March until lunchtime on Sunday 6 April 2014 with a \'meet-and-greet\' over dinner on the evening of Sunday 30 March.

The local arrangements were kindly made by Steve King (ISIS) with details on the planning page

\

**Purpose of the Code Camp**

The high level objectives of the Code Camp were:

-   To learn about the SasView development environment
-   To progress and complete tickets in an encouraging and nurturing expert environment
-   To shape the future development of SasView

In addition, on the first day, a series of specific objectives were set:

-   Address admin issues (Such as build server configuration, ensuring the right people have access to UTK server etc)
-   Work on large key tasks (integration of bumps, restructuring of documentation, compatibility with wx 3.0, refactoring of C models)
-   Address all tickets needed for Release and have the code in a release build state.
-   Address tasks that participants have brought (requests from home institution and personal pet projects)
-   Address tickets on the wish list as time/skill/interest allow

\

**Participants**

-   Paul Butler (NIST)
-   Paul Kienzle (NIST)
-   Jeff Krzywon (NIST)
-   Mathieu Doucet (SNS)
-   Andrew Jackson (ESS)
-   Torben Nielsen (ESS)
-   Miguel Gonzalez (ILL)
-   Tobias Richter (DLS)
-   Richard Heenan (ISIS)
-   Steve King (ISIS)
-   Peter Parker (ISIS)

\

**Photos**

Photos from the code camp can be found at: ​https://flic.kr/s/aHsjWgHg7G

\

**Progress/Outcomes**

There were over 100 commits to the SasView code repository, and over 50 tickets were addressed, created or updated during the week.

A survey of which versions of packages were being used was made (ticket SasView/sasview\#362 ) is mostly complete but again is viewed as too risky to deploy for this release.

Aside from these, work covering a lot of ground was done during the code camp, including a new release of Refl1D. Much of this is documented to some extent in the commits made this week and in the tickets below.

Importantly, several new developers (Torben Nielsen (ESS), Tobias Richter (Diamond) and Richard Heenan (ISIS)) were introduced to the code and have begun to make contributions. The existing developers made good use of the week to make progress on existing tasks and to address new ones.

There was discussion of the direction that SasView should head in, with a presentation from Mathieu Doucet of his web-based data reduction using Mantid. He proposed a similar approach for SasView and it was agreed that he and Torben would work on some technology demonstrations using the existing SasView code as a backend in order to allow the larger group to make a decision later this year on the way forward. A number of the long-term changes planned for SasView (for example using Bumps as the fitting engine, re-working the data structures to include constraints information, and changing the way that models are interfaced) are also required to enable the development of a web-based system with access to a HPC backend.

The general conclusion was that all participants had had a fruitful week and look forward to the next Code Camp. It has been suggested that we might increase the frequency to every 6 months, but we should at least plan to meet next spring.

\

**Tickets Created and Addressed During the Code Camp**

Milestone: SasView 3.0.0 (13 matches)
-------------------------------------

<table><colgroup><col style="width: 20%" /><col style="width: 20%" /><col style="width: 20%" /><col style="width: 20%" /><col style="width: 20%" /></colgroup><thead><tr class="header"><th><span>Ticket</span></th><th><span>Resolution</span></th><th><span>Summary</span></th><th><span>Owner</span></th><th><span>Reporter</span></th></tr></thead><tbody><tr class="odd"><td><span>SasView/sasview#392</span></td><td>fixed</td><td><span>Add new core shell ellipsoid model</span></td><td>Heenan</td><td>butler</td></tr><tr class="even"><td><span>SasView/sasview#390</span></td><td>fixed</td><td><span>Add rectangular pizm models</span></td><td>Gonzalez</td><td>Gonzales</td></tr><tr class="odd"><td><span>SasView/sasview#383</span></td><td>fixed</td><td><span>Remove the dataset drop down on single fit pages</span></td><td>ajj</td><td>smk78</td></tr><tr class="even"><td><span>SasView/sasview#381</span></td><td>fixed</td><td><span>Fits saved in Cansas format do not fit the cansas format so they cannot be reloaded</span></td><td>krzywon</td><td>krzywon</td></tr><tr class="odd"><td><span>SasView/sasview#380</span></td><td>fixed</td><td><span>Should be able to copy parameters in a way that is pasteable to excel etc</span></td><td></td><td>ajj</td></tr><tr class="even"><td><span>SasView/sasview#377</span></td><td>fixed</td><td><span>change title of simultaneous fit</span></td><td>butler</td><td>butler</td></tr><tr class="odd"><td><span>SasView/sasview#376</span></td><td>fixed</td><td><span>Get build working on Mavericks (OS X 10.9)</span></td><td></td><td>ajj</td></tr><tr class="even"><td><span>SasView/sasview#373</span></td><td>fixed</td><td><span>Provide FAQ on website</span></td><td>smk78</td><td>smk78</td></tr><tr class="odd"><td><span>SasView/sasview#361</span></td><td>fixed</td><td><span>Determine which versions of packages are being used vs nominal requirements</span></td><td>ajj</td><td>ajj</td></tr><tr class="even"><td><span>SasView/sasview#360</span></td><td>fixed</td><td><span>Clicking close button on main window raises exception</span></td><td>mathieu</td><td>mathieu</td></tr><tr class="odd"><td><span>SasView/sasview#358</span></td><td>fixed</td><td><span>Problem with Box Averaging in Qx</span></td><td>krzywon</td><td>butler</td></tr><tr class="even"><td><span>SasView/sasview#352</span></td><td>fixed</td><td><span>SasView no longer writing CanSAS XML files compliant with the schema</span></td><td>King</td><td>smk78</td></tr><tr class="odd"><td><span>SasView/sasview#347</span></td><td>fixed</td><td><span>Documentation for Pringles model</span></td><td>ajj</td><td>ajj</td></tr><tr class="even"><td><h2 id="milestone-sasview-3.1.0-9-matches">Milestone: SasView 3.1.0 (9 matches)</h2></td><td></td><td></td><td></td><td></td></tr><tr class="odd"><td><span>Ticket</span></td><td><span>Resolution</span></td><td><span>Summary</span></td><td><span>Owner</span></td><td><span>Reporter</span></td></tr><tr class="even"><td><span>SasView/sasview#389</span></td><td>wontfix</td><td><span>Simultaneous Fit panel &quot;easy setup&quot; visually broken with wx 3.0</span></td><td>ajj</td><td>ajj</td></tr><tr class="odd"><td><span>SasView/sasview#382</span></td><td>fixed</td><td><span>Add warning about using the dataset drop down on Batch page</span></td><td></td><td>smk78</td></tr><tr class="even"><td><span>SasView/sasview#374</span></td><td>fixed</td><td><span>Provide description of NIST 2D formats read by SasView</span></td><td>butler</td><td>smk78</td></tr><tr class="odd"><td><span>SasView/sasview#369</span></td><td>fixed</td><td><span>Restructure documentation infrastructure - implement</span></td><td>King/Parker</td><td>butler</td></tr><tr class="even"><td><span>SasView/sasview#368</span></td><td>fixed</td><td><span>Restructure documentation infrastructure - agree technology/plan</span></td><td>Parker/Jackson/King/Butler</td><td>butler</td></tr><tr class="odd"><td><span>SasView/sasview#366</span></td><td>fixed</td><td><span>Finish code reorg including removal of all mention of sans</span></td><td>krzywon</td><td>butler</td></tr><tr class="even"><td><span>SasView/sasview#364</span></td><td>fixed</td><td><span>Update trunk to wx 3.0</span></td><td>mathieu</td><td>butler</td></tr><tr class="odd"><td><span>SasView/sasview#363</span></td><td>fixed</td><td><span>winFuncs problem</span></td><td></td><td>butler</td></tr><tr class="even"><td><span>SasView/sasview#362</span></td><td>fixed</td><td><span>Integrate BUMPS as new optimization engine</span></td><td>kienzle</td><td>butler</td></tr><tr class="odd"><td><h2 id="milestone-sasview-4.0.0-1-match">Milestone: SasView 4.0.0 (1 match)</h2></td><td></td><td></td><td></td><td></td></tr><tr class="even"><td><span>Ticket</span></td><td><span>Resolution</span></td><td><span>Summary</span></td><td><span>Owner</span></td><td><span>Reporter</span></td></tr><tr class="odd"><td><span>SasView/sasview#385</span></td><td>fixed</td><td><span>provide reader for canSAS 2d (hdf5) format</span></td><td>krzywon</td><td>Tobias Richter</td></tr><tr class="even"><td><h2 id="milestone-sasview-4.1.0-1-match">Milestone: SasView 4.1.0 (1 match)</h2></td><td></td><td></td><td></td><td></td></tr><tr class="odd"><td><span>Ticket</span></td><td><span>Resolution</span></td><td><span>Summary</span></td><td><span>Owner</span></td><td><span>Reporter</span></td></tr><tr class="even"><td><span>SasView/sasview#388</span></td><td>fixed</td><td><span>Fix License.txt</span></td><td>ajj</td><td>butler</td></tr><tr class="odd"><td><h2 id="milestone-sasview-5.0.0-1-match">Milestone: SasView 5.0.0 (1 match)</h2></td><td></td><td></td><td></td><td></td></tr><tr class="even"><td><span>Ticket</span></td><td><span>Resolution</span></td><td><span>Summary</span></td><td><span>Owner</span></td><td><span>Reporter</span></td></tr><tr class="odd"><td><span>SasView/sasview#386</span></td><td></td><td><span>Data objects should be independent of gui</span></td><td></td><td>pkienzle</td></tr><tr class="even"><td><h2 id="milestone-admin-tasks-10-matches">Milestone: Admin Tasks (10 matches)</h2></td><td></td><td></td><td></td><td></td></tr><tr class="odd"><td><span>Ticket</span></td><td><span>Resolution</span></td><td><span>Summary</span></td><td><span>Owner</span></td><td><span>Reporter</span></td></tr><tr class="even"><td><span>SasView/sasview#387</span></td><td></td><td><span>Need to verify UTK vs. Caltech License ownership</span></td><td>butler</td><td>butler</td></tr><tr class="odd"><td><span>SasView/sasview#375</span></td><td>fixed</td><td><span>Need onboarding list</span></td><td>butler</td><td>butler</td></tr><tr class="even"><td><span>SasView/sasview#372</span></td><td>fixed</td><td><span>Build System consistency and robustness - scripts in repo</span></td><td>Tobias Richter</td><td>butler</td></tr><tr class="odd"><td><span>SasView/sasview#371</span></td><td>obsolete</td><td><span>Build System consistency and robustness - packages</span></td><td>Jackson/Krzywon/Doucet/Torben</td><td>butler</td></tr><tr class="even"><td><span>SasView/sasview#370</span></td><td>fixed</td><td><span>Build System consistency and robustness- wiki pages</span></td><td>Jackson</td><td>butler</td></tr><tr class="odd"><td><span>SasView/sasview#367</span></td><td>obsolete</td><td><span>easy developer setup</span></td><td>Parker</td><td>butler</td></tr><tr class="even"><td><span>SasView/sasview#365</span></td><td>invalid</td><td><span>Verify Correctness of Shulz Zimm Distribution</span></td><td>gonzales/butler/ajj/heenan</td><td>butler</td></tr><tr class="odd"><td><span>SasView/sasview#359</span></td><td></td><td><span>Reorganize users on danse.chem.utk.edu</span></td><td>butler</td><td>butler</td></tr><tr class="even"><td><span>SasView/sasview#349</span></td><td>fixed</td><td><span>Mac build failures</span></td><td>Peter Parker</td><td>ajj</td></tr><tr class="odd"><td><span>SasView/sasview#348</span></td><td>fixed</td><td><span>License Survey</span></td><td>butler</td><td>ajj</td></tr><tr class="even"><td><h2 id="milestone-sasview-5.1.0-1-match">Milestone: SasView 5.1.0 (1 match)</h2></td><td></td><td></td><td></td><td></td></tr><tr class="odd"><td><span>Ticket</span></td><td><span>Resolution</span></td><td><span>Summary</span></td><td><span>Owner</span></td><td><span>Reporter</span></td></tr><tr class="even"><td><span>SasView/sasview#379</span></td><td></td><td><span>Option to send data to fit panel cloned from existing one</span></td><td></td><td>ajj</td></tr><tr class="odd"><td><h2 id="milestone-sasview-next-release-1-3-matches">Milestone: SasView Next Release +1 (3 matches)</h2></td><td></td><td></td><td></td><td></td></tr><tr class="even"><td><span>Ticket</span></td><td><span>Resolution</span></td><td><span>Summary</span></td><td><span>Owner</span></td><td><span>Reporter</span></td></tr><tr class="odd"><td><span>SasView/sasview#391</span></td><td></td><td><span>Add Pegylated Vesicle Model</span></td><td>Gonzalez</td><td>butler</td></tr><tr class="even"><td><span>SasView/sasview#384</span></td><td>invalid</td><td><span>Add Method to Save and Load Fitting Parameters When Saving/Loading Fits</span></td><td>krzywon</td><td>krzywon</td></tr><tr class="odd"><td><span>SasView/sasview#378</span></td><td>fixed</td><td><span>Default &quot;load data&quot; directory to the last one used</span></td><td></td><td>ajj</td></tr></tbody></table>
