# About this repository

Before describing the release process, it is necessary to understand how this repository is organized.

In `pravega-samples`, the main branch is `develop`: all the PR requests should target `develop` branch. This differs from other repositories (e.g., `pravega`), where the main branch is `master`. On the other hand, `master` branch in `pravega-samples` mirrors the state of the highest available release. The main reason for this is that we want users cloning this repository to work by default with the most recent release of both `pravega` and the `pravega-*connectors`.

# Preparing the branch 
Preparing the branch consists of making any necessary changes to the branch you will be working on as part of releasing. There are two possible situations:

- _Major release_: This is a change to either the first or the middle digit, and it requires a new release branch.

- _Bug-fix release_: This is a minor release version over an existing release branch

# Major release
Here we describe the steps to create a major release. Let's assume that the version we want to release is `x.y.z`.

1. Tag the current commit point of the `develop` branch:
```
git checkout develop
git tag branch-x.y
git push origin branch-x.y
``` 

2. Create an issue to update `develop` branch artifacts to the release version. At the moment, the artifacts version in `gradle.properties` should be of the form `x.y.z-*-SNAPSHOT`. This issue should describe the need to change the artifacts to its release form `x.y.x`. For an example, please look this [one](https://github.com/pravega/pravega-samples/issues/125).  

3. Create a PR addressing the previous issue. That is, from your own fork and assuming that your local `your_fork:develop` branch is in sync with `pravega-samples:develop` branch, the PR should update `gradle.properties`:
```
pravegaVersion=x.y.z
flinkConnectorVersion=x.y.z
samplesVersion=x.y.z
hadoopConnectorVersion=x.y.z
```
For an example, please have a look to [this PR](https://github.com/pravega/pravega-samples/pull/129).

(In progress)

# Bugfix release
In progress.
