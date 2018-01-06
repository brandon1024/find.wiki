## NOTICE: THIS PAGE IS INCOMPLETE.

## Preface
Deployment of the extension is an important part of our development cycle. This page outlines all the important steps and considerations to take when deploying the extension to the public.

#### Versioning
Our project employs the **Semantic Versioning 2.0.0** policy, also known as SemVer, to track release versions in a consistent manner. Semantic Versioning uses a specific set of rules that dictate when version numbers should be incremented. The version number follows the format X.Y.Z, where X, Y and Z are non-negative integers, and where X is the **MAJOR** version, Y is the **MINOR** version, and Z is the **PATCH** version.

With every new release, the version number is incremented as follows:
- +1 MAJOR version when you make incompatible API changes, MINOR and PATCH versions reset to 0
- +1 MINOR version when you add functionality in a backwards-compatible manner, PATCH version reset to 0
- +1 PATCH version when you make backwards-compatible bug fixes

Once a versioned package has been released, the contents of that version MUST NOT be modified. Any modifications must be released as a new version. For a full list of rules, visit the [Semantic Versioning Specification](http://semver.org/).

## Contents:
- [Pre-release Repository Modifications](https://github.com/brandon1024/find/wiki/Deployment/pre-release-repository-modifications)
- [Private and Public Releases](https://github.com/brandon1024/find/wiki/Deployment/private-and-public-releases)
- [Packaging Source for Deployment](https://github.com/brandon1024/find/wiki/Deployment/packaging-source-for-deployment)
- [GitHub Release](https://github.com/brandon1024/find/wiki/Deployment/github-release)
- [Chrome Web Store Deployment](https://github.com/brandon1024/find/wiki/Deployment/chrome-web-store-deployment)
- [Documentation](https://github.com/brandon1024/find/wiki/Deployment/documentation)

## Pre-release Repository Modifications
When it is decided that a new release should be made, there are a couple of things that need to take place. Following the steps outlined in the preface about versioning, determine the new version number. Then, create a new branch, with `develop` as its base branch, titled `vXYZ-Pre-Release-Prep` (Where X, Y, and Z are the version numbers). In this branch, update the "version" property in the manifest. It is also appropriate to make changes to README.md or CONTRIBUTING.md in this branch, if necessary.

Once complete, create a new pull request titled `vX.Y.Z Pre Release Prep` and merge into develop when ready. Make sure to add the `release` label to the pull request.

From here, create a new pull request titled `Release vX.Y.Z-(alpha/beta) (public/private)` into the `stage` branch from `develop`. Again remember to include the `release` label. In the description, include a list of merged PR's labeled Features, Improvements, Bug Fixes. This description will also be used in the Release History wiki, and the GitHub release description. Below is an example release description:

>Release v1.2.2-beta (public):
>#### Improvements:
>- #96 Display Info Message In chrome:// and Web Store
>
>#### Bug Fixes:
>- #98 Exclude Style Element from Search
>- #99 Subsequent Occurrences of Regex Improperly Highlighted

## Private and Public Releases
A release can be either private or public. A private release is not released to the Chrome Web Store and never reaches the `master` branch. A public release, however, is released to the Chrome Web Store from the `master` branch.

Private releases are a way to test the extension thoroughly before it is released to the public. This ensures that bugs are not introduced to the public version. When a release transitions from `develop` to `stage`, it is typically left in the `stage` branch to saturate until it is deemed acceptable for public release, at which time it should transition into `master`. 

Private or public release should NEVER have the `develop` branch as its source. Only `stage` and `master` branches are suitable for releases.

## Packaging Source for Deployment
Once a release has made it to the `master` branch, it is ready to be packaged. From the repository home, switch to the master branch, then click the green `Clone or Download` button, and select `Download ZIP`. Once the compressed folder is downloaded, unzip it to a new folder titled `find`. Make sure the folder structure is correct, i.e. the find folder contains subfolders and the `manifest.json` file.

In Chrome, navigate to `chrome://extensions/` and enable developer mode. Select `Pack entension` and browse for the extension root directory (the find folder). Then, click `Pack Extension`. This will create a crx file.

## GitHub Release

## Chrome Web Store Deployment

## Documentation