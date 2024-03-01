**Work-in-progress** This procedure is not finalized and is for testing purposes only. Please modify this page if you have any issues with any step of the process.

Steps to create a distribution using a branch from a sibling (sasdata, sasmodels, and bumps) repo:

Create a branch in SasView based on the release branch you want this feature or bug fix to be included in:
If you have an existing branch skip to step 2
Checkout the branch you want your branch to based off. This will typically be main​, but could be a specific release branch git checkout <branch_name>​
Create a new branch git branch <new_branch>​ or, to create and checkout the branch in a single command git checkout -b <new_branch>​

Checkout the new or existing branch if you haven't already done so.
git checkout <new_branch>​

Modify the SasView file .github\workflows\ci.yml
Look for the step named Fetch sources of sibling projects​
Change --branch=master​ to --branch=<new_branch>​ for the sibling repository or repsoitories you've made changes to.
The repository is the next item on the line if you aren't sure.
This can be repeated for any number of sibling repositories

Commit and push changes
Add your changes (git add ci.yml)​
Commit your changes with a useful message (git commit -m "Use sibling branch <new_branch> in CI")​
Push your changes to GitHub (git push)​

Download the installer
Navigate to https://github.com/SasView/sasview/actions
In the Filter workflow runs​ search box, search for branch:<new_branch>​ with no space between branch and <new_branch>
Click on the commit message link, which should be the first column of the table, to get to the summary page for the workflow.
Scroll down to the bottom of the page.
Download the installer specific to your operating system.
Note - Do ​__NOT__ attempt to install the Debug​ version of the installer. It is for GitHub Action testing purposes only.

(Optional) Delete your branch.
Once your testing is complete and you feel the changes in the sibling repository are working as expected, please delete the <new_branch>​ in SasView.