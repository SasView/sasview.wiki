Announcements
==============
- James with us until March-ish
- Summer student projects - start thinking about projects and applying
- Refactor Hackathon V - planning for late February
- Last technical meeting for 2026 - next meeting January 7, 2027
- Fortnightly meeting on December 15 will be last for 2026 - restart January 12, 2027

AI Discussion
=============
  - Started from a discussion during the last Contributor Camp and led to https://github.com/SasView/sasview/pull/4180
  - What should our AI policy for SasView be?
    - Can we take inspiration from the Mantid [AI policy](https://github.com/mantidproject/mantid/blob/main/AI_POLICY.md) and [AGENTS.md](https://github.com/mantidproject/mantid/blob/main/AGENTS.md)
    - How can a developer tell that code does not breach copyright?
    - Higher-quality LLMs do take account of licences for linking modules - e.g. Claude noticed a licence mismatch - maybe make this explicit ourselves.
    - Want to push this soon given the rise of AI in software.
    - Need to make sure PRs remain a sensible size, so high-quality reviews are possible - check existing SasView guidance.
    - Can we include existing developer guidance from the wiki?
  - The Mantid policy has some good broad ideas, but is perhaps too specific in places. We will collate and examine alternative policies in the technical meeting on 11th December.
  - Today's focus: AI policy
    - Common themes:
      - Protections without limiting contributions
      - A person behind the contribution whom understands the contribution. Not 'The AI told me to'
    - What is the problem we are trying to solve and how does an AI policy solve it?
      - A set of standards about what is acceptable and what is not. No unwritten rules
    - What can we enforce without limiting our community?
      - Tools used are your own, but you are responsible for the contribution. - Paul B. - KISS
      - Outside contributors that may be AI agents? Treat like all other PRs. Accept useful contributions regardless of the source.
    - A lot of new AI-driven contributions already. Not only from outside contributors. (The call is coming from inside the house!)
    - Easier to say what we don't allow than what we do allow.
      - The following are not allowed (as suggested by Wojtek) - for simplicity:
        - Fully autonomous submissions. An AI agent may not open issues, post comments, or submit pull requests on its own.
        - Unreviewed submissions. Do not submit AI-generated code, text, or review suggestions that you have not checked or cannot explain.
        - Misleading attribution. Do not present substantial AI-generated work as entirely your own, list an AI tool as a co-author, or let it sign off on a commit.
        - Copyright violations. Do not submit AI-generated material that you do not have the right to contribute.
    - Facility-driven conversations may drive this
    - pydantic: https://pydantic.dev/docs/validation/latest/get-started/contributing/#ai-policy - 'We reserve the right to close any PR without reason at our discretion'
    - Only one PR for new contributors - Limits new contributions, but __"This policy is set to avoid unnecessary burden on repository maintainers."__ (from mantidimaging) Maybe keep the language but not the 1 PR policy.
    - Agents opening PRs/issues/comments is different than AI helping summarize changes/issues
    - Mantid policy: Reviewed every line - How can we enforce this? Previously, an implication that a human wrote the code, now that isn't true. Dealing with AI generated code that the first human never looked at it. __May make the review more difficult.__
      - How detailed does the human review need to be?
    - Any policy will be under continuous review and the policy may change in the future. Dynamic area
    - AI reviews - speeds up initial review, but may allow a quick rejection/list of suggestions
    - Get something out now - Submitter is responsible for any submission.

[Refactoring Project Hackathon IV](https://github.com/SasView/sasview/wiki/RefactorHackathon%E2%80%902026%E2%80%90IV) from Dec. 7th-9th recap
=============
  - Discussion topic we did not resolve:
    - Clarifying the role of the `SasData`, `SasMeasurement`, and `SasDerivedMeasurement` data objects, and how they will be implemented in both SasView and SasData.
  - Work done:
    - SasData: Import all example data working: https://github.com/SasView/sasdata/pull/275 and https://github.com/SasView/sasdata/pull/276
    - Fitting Perspective Implementation: https://github.com/SasView/sasview/pull/4278
    - 2D plotting subsystem: https://github.com/SasView/sasview/pull/4275
    - DataReferences: https://github.com/SasView/sasview/pull/4265

Release Cycle
=============

- 6.2.1
  - Released today - https://github.com/SasView/sasview/releases/tag/v6.2.1
- 6.3.0
  - March 2027-ish
  - Potential New Features:
    - Undocking/docking windows (already in)
    - Undo/redo stack (already in)
    - Parameter Sliders (PR: https://github.com/SasView/sasview/pull/3790 or https://github.com/SasView/sasview/pull/4205)
    - FreeForm SAS (Draft PR: https://github.com/SasView/sasview/pull/4152)
    - SANDView (branch: https://github.com/SasView/sasview/tree/sandview)
- 6.4.0
  - Will we have a v6.4.0? Depends on our branch management scheme and where we are with the refactor project
- 7.0.0alpha1
  - As soon as the fitting perspective is functional using the new data objects
  - Merge sasdata refactor branch into master ASAP
  - Any new feature should use the refactored data objects, not the old objects
  - Deprecation warning to old objects/features
  - sasdata 1.0.0alpha1 release sooner rather than later (Dec. 2026)
- 7.0.0 (final)
  - ¯\\_(ツ)_/¯ (late 2027...?)

Managing refactor branches: to cherry-pick, merge, or rebase? Squash-merge or merge PRs?
==========================================
  - Keeping the refactor branches up-to-date with the default branches is becoming more and more difficult. Force-pushes are blocked from the default and refactor_24 branches for now, which limits rebase options
  - Likely will get the sasdata refactor work into the default branch this month or January - 1.0.0alpha1 coming soon after
  - SasView depends a lot on the release schedule and where we are with the refactor when the 
  - https://www.atlassian.com/git/tutorials/merging-vs-rebasing
  - Cherry-pick:
    - Pros:
      - Cleaner commit history that matches the changes from another branch, but not the exact history
    - Cons:
      - Large number of commits make it harder to manage
  - Merge:
    - Pros:
      - Easiest to perform and manage
      - No force-pushing required which changes history for others who have checked out the branch
    - Cons:
      - Each merge creates a single, extra commit in the history which is propagated into other branches as that branch is merged in
  - Rebase:
    - Pros:
      - Cleanest commit history (all commits from the base branch are the original commits)
    - Cons:
      - Changes the commit history for the rebased branch by moving commits in time and creating
  - PRs
    - Squash-merge
      - Single commit - useful for small change sets, but loses history
    - Merge
      - Same pros/cons as a branch merge

MacOS GitHub runner limitations
===============================
  - Need to minimize the number of runners for PRs - failed builds because GitHub doesn't have enough resources
  - Currently only test against one python version on push, but pull request builds test against 4 versions, plus build, plus test the build (6 macOS runners total)
  - Use our own runner? Would need our own Mac available - one at ISIS that may be available (James to check) - ESS has a Mac runner for this purpose.
    - Same yaml file, but specify the github runner in the repo settings. Runner needs to access GitHub (one-directional for security purposes)
    - James to look into the STFC-side and reach out to Piotr if unable to