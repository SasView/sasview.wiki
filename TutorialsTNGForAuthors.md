SasView Tutorials: The Next Generation - Author Instructions
============================================================

Follow this link to see the [current list of Tutorials](#tutorials--authors).

Or to read about the philosophy behind the current suite of tutorials [here](https://github.com/SasView/sasview/wiki/TutorialsTNG).

Software
--------

You will need to install [​LibreOffice Writer](https://www.libreoffice.org/) if you do not already have it installed.

LibreOffice is what used to be Open Office and is free to download and use! We have also chosen this program because it offers an 'open' document format that our version control system can recognise, and because it allows us to generate several different types of document format from this (eg, PDF, etc).

Tutorial Template
-----------------

Click [​here](https://www.sasview.org/downloads/sasview_tutorial_template_v5.fodt) to download a Tutorial template for LibreOffice Writer.

Contributing a NEW Tutorial
---------------------------

Here are some simple steps to contributing a *new* Tutorial:

-   Download the Tutorial template above

<!-- -->

-   Rename the template to something descriptive of the Tutorial you are about to write (but keep the filename manageable!)
    -   filenames must be lowercase
    -   separate words in filenames by underscores, nothing else please!
    -   keep the file extension as .fodt

<!-- -->

-   Open your Tutorial file in LibreOffice Writer and edit the parts in yellow highlight
    -   on Page 1: give your Tutorial a title
    -   on Page 2: add your name and email address to the list of contributors
    -   on Page 3: state the Objective of the Tutorial

<!-- -->

-   Write your Tutorial!
    -   *Remember, a Tutorial is self-paced instruction that provides a step-by-step approach to some learning unit. Keep your Tutorial readable and goal-driven. Include screenshots and illustrative results.*
    -   Existing tutorials also include 'abstract', 'tip' and 'aside' boxes for additional context and visual appeal:

#### Example 'Abstract'

![abstract](https://github.com/SasView/sasview/assets/10938679/6806ad51-2a79-4704-9577-8f17fe2dfd51)

#### Example 'Tip'

![tip](https://github.com/SasView/sasview/assets/10938679/86202dc9-4782-4d2f-9df4-eb026e0c7e3d)

#### Example 'Aside'

![aside](https://github.com/SasView/sasview/assets/10938679/15faeb61-9431-4ffa-8da0-9a0f6a39a358)

<!-- -->

-   Save your Tutorial

What you do next depends on whether you think you will need to edit your Tutorial (or any other Tutorials) in the future:

-   I do *not* want to edit Tutorials:
    -   simply email the Tutorial to [​tutorials@sasview.org](mailto:tutorials@sasview.org) - if it is a rather large file it might be an idea to zip it first!

<!-- -->

-   I do want to edit Tutorials:
    -   if you do not already have one, create yourself a [​GitHub](https://github.com/join?source=header-home) account
    -   login to GitHub
    -   in the search box at the top of the window type 'SasView/tutorials' (without the quotes!) and press return
        -   you should now be looking at the Tutorials repository
    -   click on the button marked 'Add file' to the left of the green button, and then 'Upload files'
    -   drag-over or choose the Tutorial file you want to upload
    -   in the narrow box under the heading 'Commit changes' add a *short* title for your upload; eg, 'Added tutorial on X'
    -   *(optional) if you want you can add a more detailed description of what you are uploading in the bigger box*
    -   click the green button marked 'Commit changes' to add your Tutorial file to the repository


![repo](https://github.com/SasView/sasview/assets/10938679/4a749e1f-e8e5-4057-8994-daaef7ea742a)

Editing an EXISTING Tutorial
----------------------------

IMPORTANT! Once a Tutorial file is in the repository it is available for anyone to work on and make changes. Provided all authors *pull* a copy of a file from the repository, make their changes, and then *push* the changed file back to the repository, Git will ensure that one authors changes are not compromised by another authors changes.

-   To *pull* a Tutorial file from the repository:
    -   login to GitHub
    -   navigate to the 'SasView/tutorials' repository
    -   click on the Tutorial file you wish to edit
        -   the document contents will be displayed; in the case of a Tutorial file this will be a lot of XML!
    -   click the button on the right marked 'Raw'
    -   right-click anywhere on the page and choose 'Save as…'
    -   save the Tutorial file (as type 'OpenDocument Text', nothing else please!)

*Warning: Unless you really are a [​steely-eyed missile man/woman](https://en.wiktionary.org/wiki/steely-eyed_missile_man) we do not advise that you edit the XML directly* !!!

-   Edit the Tutorial in LibreOffice Writer!

<!-- -->

-   Save the Tutorial!

<!-- -->

-   To *push* the Tutorial file back to the repository:
    -   login to GitHub
    -   navigate to the 'SasView/tutorials' repository
    -   click on the button marked 'Upload files' to the left of the green button
    -   drag-over or choose the Tutorial file you want to upload
    -   in the narrow box under the heading 'Commit changes' add a *short* title for your upload; eg, 'Changed/added X to the tutorial on Y'
    -   *(optional) if you want you can add a more detailed description of what you have changed in the bigger box*
    -   click the green button marked 'Commit changes' to add your Tutorial file to the repository

Tutorials & Authors
-------------------

The following table lists suggested and requested tutorials, their authors, and production status:

|                                           |          |            |            |                                              |
|-------------------------------------------|----------|------------|------------|----------------------------------------------|
| **Tutorial**                              | **Type**  | **Author** | **Status** | **Comment**                                  |
| Getting Started                           | required  | SK         | Done       |                                              |
| Simple 1D Fitting                         | required  | SK         | Done       |                                              |
| Simultaneous 1D Fitting                   | required  | SK         | Done       | But need to check issue lodged against this  |
| Batch & Chain 1D Fitting                  | required  |            |            | Should include Combined Batch Fitting        |
| Using Constraints                         | required  | SK         |  Done      | Incorporated in Simultaneous 1D Fitting      |
| Working with Polydispersity Functions     | required  |            |            |                                              |
| 2D Fitting                                | required  |            |            |                                              |
| Fitting Magnetic SANS                     | required  |            |            |                                              |
| Fitting SESANS                            | required  |            |            |                                              |
| P(r) Analysis                             | required  | JD         | Done       |                                              |
| Invariant Analysis                        | required  |            |            |                                              |
| Correlation Function Analysis             | required  | SK         | Done       |                                              |
| Writing a Simple Plug-in Model            | required  | SK         | In prep    | Using the Plug-in Model Editor               |
| Writing an Advanced Plug-in Model         | required  | SK         | In prep    | Using Python, etc                            |
| Writing a Reparameterized Model           | required  | SK         | In prep    |                                              |
| Working with Image Data                   | required  |            |            | Using the Image Viewer Tool                  |
| Simulating 2D SANS Data                   | required  |            |            | Using the Generic Scattering Calculator Tool |
| Understanding Orientation Angles          | required  |            |            |                                              |
| Using Slicers                             | required  |            |            | To include batch slicing                     |
| Using Linearized Fits                     | required  |            |            |                                              |
| Using the Generic Scattering Calculator   | required  |            |            |                                              |
| Subtracting a Model Calculation from Data | suggested | AJ         | Done       |                                              |
| etc                                       |           |            |            |                                              |
