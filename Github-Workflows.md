## Branch Naming

The branch naming convention is as follows:
* For new features: `feature/<issueNum>-description`
* For bug fixes: `bugfix/<issueNum>-fix-description`
* For hotfixes: `hotfix/<issueNum>-urgent-fix-description`
* For documentation: `docs/<issueNum>-description`
* For refactoring: `refactor/<issueNum>-description`
* For improvements: `improve/<issueNum>-description`

## Commit Guidlines

* Commit and push frequently.
* Commit messages should be meaningful and descriptive.
* Ensure commits are relavant to the branch topic.

## Issues Workflow

* Title format: `[Label] Title`
    * Labels: `Feature`, `Bug`, `Hotfix`, `Documentation`, `Refactor`, `Improvement`
* Workflow:
    1.  Claim the issue by assigning it to yourself.
    2.  Add the appropriate labels to the issue.
    3.  Add the issue to the `Course Scheduling Client` project.
    4.  Provide visuals or a detailed description of the feature/improvement.
    5.  Link a branch to the issue.

## Pull Requests (PRs):

* Title format: `[Label] Title`
    * Labels: `Feature`, `Bug`, `Hotfix`, `Documentation`, `Refactor`, `Improvement`
* Keep PRs small and focused. Ideally under 500 lines of code.
* Workflow:
    1. Assign the PR to the appropriate reviewer.
    2. Add the appropriate labels to the PR.
    3. Add the pull request to the `Course Scheduling Client` project.
    3. Provide a detailed description of the changes made.
    4. In the PR description, link to the related issue using keywords like `Resolves #<issue number>` or `WIP #<issue number>`.
    5. Ensure the PR passes all checks before merging.