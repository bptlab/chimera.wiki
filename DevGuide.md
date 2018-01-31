## Setting up the development enviroment

### Configuring your IDE

To ensure a uniform code style, developers have to observe certain style conventions. This is achieved easiest by importing the following Formatter.xml into your IDE.

## Development Process

### Working with branches
**Todo: harmonize this with github's pull requests**
* Main development branch is dev
* For larger issues feature branches should be created
* Rebase your feature branch often to avoid that it "drifts apart"
* Merge feature branches into dev with --no-ff option to git
* Write understandable commit messages (during interactive rebasing of your feature branch)

### Releasing a new Version

* Increase the version number in pom.xml
* Merge dev into master
* Tag the commit `git tag -a v1.X.Y -m "Release 1.X.Y"`

## How to write Tests

Here we describe how to create new tests for Chimera. The features that are currently tested (and the ones for which tests need to be written) are documented in [[TestedFeatures]].