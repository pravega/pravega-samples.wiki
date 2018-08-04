# About this repository

Before describing the release process, it is necessary to understand how this repository is organized.

In `pravega-samples`, the main branch is `develop`: all the PR requests should target `develop` branch. This differs from other repositories (e.g., `pravega`), where the main branch is `master`. On the other hand, `master` branch in `pravega-samples` mirrors the state of the highest available release. The main reason for this is that we want users cloning this repository to work by default with the most recent release of both `pravega` and the `pravega-*connectors`.

# Preparing the branch 
Preparing the branch consists of making any necessary changes to the branch you will be working on as part of releasing. There are two possible situations:

- _Major release_: This is a change to either the first or the middle digit, and it requires a new release branch.

- _Bug-fix release_: This is a minor release version over an existing release branch

# Major release
Here we describe the steps to create a major release. Let's assume that the version we want to release is `x.y`.

1. Tag the current commit point of the `develop` branch:
```
git checkout develop
git tag branch-x.y
git push origin branch-x.y
``` 

(In progress)

# Bugfix release
In progress.
