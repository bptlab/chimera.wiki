# Github Workflow
This page explains the development workflow that the project follows.

## Creating new features
Chimera employs two permanent branches `master` and `dev`, as well as feature branches.

### Start work on a new feature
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
1. now is the time to write a helpful commit message, *do not just commit all of the individual commit messages* that github shows you. Instead, rewrite them following the [commit message guidelines](Styleguides#writing-good-commit-messages).
1. close the issue for the feature simply by adding a comment "Closes #42" or "Fixes #99".
1. delete the feature branch after the successful merge. 

## Releasing a new version
Future releases of Chimera are planned in the [roadmap](Roadmap), which defines milestones, their goals and main features.
For each milestone in the roadmap, [Github milestones](https://github.com/bptlab/chimera/milestones) are created to track the concrete issues (bugs, features, discussions) that are part of the milestone and will be included in the release. When all of the issues in the milestone have been closed it is time for a new release.

The Chimera project follows the following release process: 
1. Increase the version number in the Maven build file `pom.xml`
1. Update the changelog by creating a new section for the release and moving the added, changed, deprecated, and deleted feature from the \[unreleased\] section to the new section
1. Create documentation for new features and adapt documentation of changed features in the wiki. Mark deprecated and deleted features accordingly in the wiki
1. Create a pull request to merge `dev` into `master` with the title "Release 1.X"
1. Summarize the main changes in the release based on the changelog
1. Merge the pull request **without squashing or rebasing**. Because feature branches are squash merged into `dev` and only small bugfixes are allowed directly into `dev`, the history should be sufficiently clean.
1. Tag the merge commit either in with Github's [release feature](https://github.com/bptlab/chimera/releases) or using git `git tag -a 1.X.Y -m "Release 1.X.Y"`
1. Merge `master` back into `dev` so that the release commit is part of the `dev` branch. This should be a fast-forward merge.