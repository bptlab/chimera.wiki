# Github Workflow
This page explains the development workflow that the project follows.

## Working with branches
Chimera employs two permanent branches `master` and `dev`, as well as feature branches.

### Starting a new feature
To work on a feature, contributors should create a feature branch named something like `42_enhance-flux-compensator`, i.e. the number of the github issue followed by an underscore and a short summary what the issue is about. Bugfixes that can be done in a short amount of time (< 2h) can be directly committed into the `dev` branch. For lager bugfixes please create also a new branch.

### Rebasing your work
While you are working on a feature branch remember to rebase it onto the `dev` branch regularly to integrate the latest changes. To do this you simply fetch the branches from remote and rebase your feature branch on top of it:
```
git fetch origin
git rebase origin/dev
```

### Merge into `dev`
When you are finished with the feature or bugfix you should follow the following steps to merge it into `dev`:
1. create a **pull request** in github selecting `dev` as base and your feature branch as "compare".
1. (optional) you might need to solve merge conflicts
1. add your feature to the changelog in the \[unreleased\] section
1. copy the [template for pull requests](PULL_REQUEST_TEMPLATE.md) and provide the necessary information.
1. ask another contributor for a review.
1. (optional) integrate the changes suggested by the review by committing into your branch.
1. merge the pull request using the "squash and merge" option, this will take all of your commits and squash them into a single commit, which helps to keep the history clean (One feature, one commit).
1. now is the time to write a helpful commit message, *do not just commit all of the individual commit messages* that github shows you. Instead, rewrite them following the commit message guidelines.
1. close the issue for the feature simply by adding a comment "Closes #42" or "Fixes #99".
1. delete the feature branch after the successful merge. 

## Releasing a new version

* Increase the version number in pom.xml
* Merge dev into master
* Tag the commit `git tag -a 1.X.Y -m "Release 1.X.Y"`