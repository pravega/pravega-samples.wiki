# About this repository

Before describing the release process, it is necessary to understand how this repository is organized.

In `pravega-samples`, the main branch is `develop`: all the PR requests should target `develop` branch. This differs from other repositories (e.g., `pravega`), where the main branch is `master`. On the other hand, `master` branch in `pravega-samples` mirrors the state of the highest available release. The main reason for this is that we want users cloning this repository to work by default with the most recent release of both `pravega` and the `pravega-flink/hadoop-connectors`.

# Preparing the branch 
Preparing the branch consists of making any necessary changes to the branch you will be working on as part of releasing. There are two possible situations:

- _Major release_: This is a change to either the first or the middle digit, and it requires a new release branch.

- _Bug-fix release_: This is a minor release version over an existing release branch

**Important**: At the moment, the release of `pravega-samples` depends on the release of [`pravega`](https://github.com/pravega/pravega/releases), [`flink-connectors`](https://github.com/pravega/flink-connectors/releases) and [`hadoop-connectors`](https://github.com/pravega/hadoop-connectors/releases). Please, do not start the release process until such dependencies have been released.

# Major release
Here we describe the steps to create a major release. Let's assume that the version we want to release is `x.y`.

1. Tag the current commit point of the `develop` branch:
```
git checkout develop
git tag branch-x.y
git push origin branch-x.y
``` 

2. Create an issue to update `develop` branch artifacts to the release version. At the moment, the artifacts version in `gradle.properties` should be of the form `x.y.0-abc-SNAPSHOT`. This issue should describe the need to change the artifacts to its release form `x.y.0`. For an example, please look this [one](https://github.com/pravega/pravega-samples/issues/125).  

3. Create a PR addressing the previous issue. That is, from your own fork and assuming that your local `your_fork:develop` branch is in sync with `pravega-samples:develop` branch, the PR should update `gradle.properties`:
```
pravegaVersion=x.y.0
flinkConnectorVersion=x.y.0
samplesVersion=x.y.0
hadoopConnectorVersion=x.y.0
```
For an example, please have a look to [this PR](https://github.com/pravega/pravega-samples/pull/129).

4. Create an issue to denote the need for creating a new release branch `rx.y`. You can see an example [here](https://github.com/pravega/pravega-samples/issues/128).

5. Address the previous issue by creating a release branch and tagging it:
```
git checkout -b rx.y
git push origin rx.y
git checkout rx.y
git tag vx.y.0
git push origin vx.y.0
```
6. Create release candidate on GitHub. On the GitHub repository page, go to releases and create a new draft. Fill out the recently created tag `vx.y.0` and then fill the title and short release notes.

7. Publish the release candidate from GitHub. Once this is all done, publish the release candidate by clicking on the button on the draft page.

8. At the beginning of this page, we mentioned that the `pravega-samples:master` branch should reflect the state of the release with the highest number. As this is a major release, this must be the highest release number. Therefore, we need to create an issue to merge the release branch `rx.y` into `master`. 

9. Create a PR to address the previous issue. One way to approach this is to synchronize your local fork to be sure that you see branch `local_fork:r0.3`. Then, create a PR from `local_fork:r0.3` to `pravega-samples:master`. This will update  `pravega-samples:master` with all the code changed from `develop` and the correct release artifact version in `gradle.properties`. 

10. Create a new issue to update `develop` branch to the artifacts for the new major version to come. You can see an example [here](https://github.com/pravega/pravega-samples/issues/130).

11. Create a PR to address the previous issue. This PR should at least update `gradle.properties` of `pravega_samples:develop` branch as follows:

```
samplesVersion=x.(y+1).0-SNAPSHOT 
or 
samplesVersion=(x+1).0.0-SNAPSHOT
```

Depending on the new version number to come.

Moreover, normally the artifact from the other projects would have been updated as well. For this reason, we can update the snapshot version for the Pravega components as follows (assuming new version is `x.(y+1).0`):
```
pravegaVersion=x.(y+1).0-abc-SNAPSHOT
flinkConnectorVersion=x.(y+1).0-abc-SNAPSHOT
hadoopConnectorVersion=x.(y+1).0-abc-SNAPSHOT
```
The actual artifact id (`x.(y+1).0-abc-SNAPSHOT`) is available in the [Pravega jFrog repository](https://oss.jfrog.org/jfrog-dependencies/io/pravega/) where snapshots are published. Please, check the most recent version to correctly set these values for each artifact. 

# Bugfix release
In progress.
