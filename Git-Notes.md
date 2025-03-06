# Project Workflow

The default branch for the project is the 'main' branch. This follows the current convention for git.

As a commit member to this project, you should be able to branch the project from the current HEAD (or wherever in history you are located) and do your work on that branch. This allows for parallel work on the project with different team members working on different things concurrently.

This project is following a simple workflow that has one long-lived branch. It is not currently part of a CI/CD pipeline. This may change. The cloud infrastructure is not currently part of this project.This may change.

When I start my task, I normally 'branch' the code at the HEAD of the default or environment branch, for example the 'dev' branch and begin development on the new branch I took from the parent branch. We'll use the 'dev' branch for this section as the parent branch. The new branch name convention is to use either the feature name as part of the branch name or the issue description as part of the branch name. This allows other developers to understand the context of my changes to this branch. I work on this branch in a copy on my local machine. I may make one or more commits, with meaningful commit messages - these are messages to your future self and other developers about what changes you are making and, possibly the why. These are to my local copy. I must stage my collection of commits, one or more then push this set to the remote git repository. In our case, this is on GitHub.

Note that formatting and style changes should not be done as part of a your work on a task. Instead, a separate issue should be created to address these non-functional changes. This makes pull requests much simpler to complete. Trivial formatting changes, for example removing a single extra space at the end of the line on a single line is fine but removing the same from 10 or more lines is not. It makes reviewing the pull request very noisy.

When I complete my task and I think this is ready for the team and quality assurance to use my work, I would make a pull request (GitHub) to prepare to merge my changes with the parent (dev) branch and tag other team members for a code review. This review might be a quick change requiring little work by the reviewer or it might be more formal, lengthy review. All my changes need to be pushed to the remote GitHub repository. Otherwise, my team members cannot review the changes.

The pull request review might need changes or have comments. I should answer any comments or changes to ensure that the reviewer has been satisfied. Assuming that my reviewers have agreed with my changes, I then complete the pull request and merge my changes into the dev branch. I will need to resolve any merge conflicts between my work and work already committed to the dev branch. Note that the merge resolution - solving the conflicts - happens on my local copy. That means I need to push the resolved version to the remote repository.

Once my task has been completed and my changes merged into the parent branch, the history of my work has been captured on the parent branch. This means that the remote branch and your local branch are no longer needed. It is expected that the developer has responsibility for cleaning up their branches _after_ a release. I should plan time to do this cleanup appropriately. Note that there may be tools and scripts in other projects to assist you in this cleaning.

## Environments

Many projects have multiple environments to support different business needs from developer to end user.

For example, we could have three environments, PROD (production), QA (quality assurance) and DEV (development) as well as a local (my machine) environment. My local environment is where I work on my current task and this may be unstable as I do my work. If it depends on a database like PostgreSQL, I would probably talk to the DEV environment PostgreSQL database unless I was working on the database itself. This reduces uncertainty in my work. If I depend on a working database for my task, having a known working system speeds my work.

When I commit my work to my branch, it might trigger an automated workflow to build my work (or not). Other members of the team are unaffected by this work, but they could pick up my work by checking out this branch and continue working on the task I had.

## Other notes

As the administrator for the project, I can set the default branch to anything I want. We follow the current convention. Note that older projects in git may use the 'master' branch as the default. You can check which branch is the default by finding the first commit.

Additionally, there may be constraints applied to the default branch which may only allow certain people in the team to merge changes onto the default or other branches that automatically deploy changes to an environment.

## Things not discussed here

Note that there is no discussion herein about the specific workflow, additional tools, moving back in the history or dealing with partial releases 'cherry picking'. These are outside the scope of this document.

## Page Glossary

branch - a copy of the appropriate long-lived project history at a point in time. Changes to this copy does not affect the parent branch. Branches (other than specific long-lived named branches) are intended to be temporary to allow for specific work, tasks or issue resolution and have a defined life cycle of 1. branch creations from parent, 2. work to solve the task, 3. review by peers, 4. merging to the parent branch, 5. branch deletion. Obviously, branch deletion does not apply to long-lived branches.

CI/CD - Continuous Integration/Continuous Deployment: An automated pipeline that builds project assets, runs automated tests and deploys them to a specific environment.  