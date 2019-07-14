Hello. This page is describing basic rules with VCS on the project.
Please kindly read it and apply in your collaboration activities.
***
## General rules
1. Force pushes are strictly prohibited. In case you did a force push you need to notify all the developers so they could freeze their work until the branch is restored (not applicable for feature branches, only develop/master/release*)
1. We are using git-flow. No direct pushes to develop/master/release* allowed. 
1. We use pull requests. One approval is required to proceed with merging. The pull request owner should merge his pull requests once build checks are completed and one approval collected.
1. Naming of branches is to be as the following:

    `master`

    `develop`

    `release-<version>`

    `feature/<feature_name>#<issue_number>`

    `hotfix/<fix_name>#<issue_number>`

5. While creating the pull request keep `eignatik` and `lightway82` in reviewers list and assigned list as well.
6. You are allowed to make forks. But don't work with the project using forks. Always clone the project.
7. When writing commit messages please use the following template:

> #<track_number> <short description>

> <optional_detailed_description>

Example:

> #2099 Create new domain entity

> All related classes to user domain.

## Git flow

[Quick reference to git-flow ](https://datasift.github.io/gitflow/IntroducingGitFlow.html)

![](https://datasift.github.io/gitflow/GitFlowFeatureBranches.png)


## Project configuring
Refer to ...