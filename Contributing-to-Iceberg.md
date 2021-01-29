
# Contributing to Iceberg

Thank you in advance for your interest to improve Iceberg. 
This page explains how to do it in two ways: changing the Source Code and changing the Wiki documentation.


## Contributions to Source Code

Since Iceberg is included in Pharo (from 6.0), contributors normally propose changes to this project with the final motivation of getting them to be merged into a version of Pharo (either Pharo-development or -stable).

To do that, it's needed to create a pull request to one of the following branches:
- For Pharo-stable, use the `master` branch.
- For Pharo-development, use the latest `dev-` branch.

### Installation

Loading Iceberg in Pharo is more difficult than updating other projects -that just use a "Metacello script"- since normally Metacello will rely on Iceberg to update Iceberg.

That's the reason to have [a bash update script](/scripts/testUpdateIceberg.sh) that performs some pre- and post-load actions.
Steps to use it:
1. Open a terminal
2. Clone this repository and checkout the right branch
3. Execute `./scripts/testUpdateIceberg.sh --dev`

About Windows platform, we know it worked in the MING64 Bash Console that came by installing git (around 2020).


## Contributions to Wiki
 
We count with [a bash script](../scripts/sync-wiki.sh) that deploys the markdown files in `doc/` directory to the Wiki section.
The entry point for the wiki is the [Home page](Home.md).

A while ago, Travis CI executed such bash script each time the `master` branch changed.
This is not working for the moment, but contributors can execute the following command in a terminal:

```
export GH_TOKEN=<<TOKEN>> && ./scripts/sync-wiki.sh
```

where `<<TOKEN>>` is a [GitHub Personal Token](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token) with repo:write permissions on this repository.









------




This [video](https://youtu.be/yGr5HvVWM0M) shows how to contribute to Iceberg.
For this, you should update your Iceberg installation and then just do a pull request.
This means that you need to start by forking https://github.com/pharo-vcs/iceberg

- Path 1: Clone and pull (easy)
  - Clone your fork
  - Checkout the latest development branch (e.g., dev-0.7)
  - Pull from pharo-vcs/iceberg
  
  This path does not always work, as this is kind of self-brain surgery. Iceberg is updating itself.
  If this does not work, go to Path 2
  
- Path 2: Install from scratch (if Path 1 does not work)
  - Use the script in the README file to unload and reinstall iceberg
  - Make sure you use the latest development branch in the Metacello script (e.g., dev-0.7)
  - Clone your fork and checkout the development branch
  
Once you have the correct version, you can load the tests by loading the development group of the baseline.