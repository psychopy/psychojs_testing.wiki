_[Home](Home) - Github Workflows_

***

# Overview
GitHub Workflows let you perform compilation, deployment, and testing, via jobs that run on virtual machines. The workflows can be found via the "Actions" tab in this repo. Environment variables that are used to connect to the stager and BrowserStack are stored as GitHub Secrets. Below we list the GitHub Workflows that are available.

# Compile psyexp to js
See [Compiling the test experiments from psyexp to JS](Compiling-the-test-experiments-from-psyexp-to-JS). This workflow is triggered manually.

# E2e test selected_devices
This workflow:
1. [Deploys the test experiments]((Deploying-the-test-experiments-with-a-PsychoJS-build)) with a build of a branch/tag/PR of the PsychoJS library to the stager.
2. [Runs all tests](Overview-of-e2e-tests) via BrowserStack on a [subset of platforms](Platform-subset-list), uploading [test logs](Organization-of-e2e-test-logs) to the stager. The logs can be identified as follows:
    * As **branch** the current branch/tag/PR of the PsychoJS library
    * As **testrun** `selected_devices`
    * As **test** `all tests`
3. If any of the tests fail, the workflow fails

The workflow is triggered in two ways:
* Automatically on a push or a pull request from a branch that is part of the PsychoJS repo
* Pull requests from forks need to be triggered manually, since forks do not have access to the required GitHub secrets. In this case, first perform a manual code review to see if no malicious code has been injected, then trigger the workflow manually by specifying the correct GitHub repo and branch/tag/PR.

# E2e test all devices
This workflow:
1. Cleans up the [test logs](Organization-of-e2e-test-logs)
2. [Deploys the test experiments](Deploying-the-test-experiments-with-a-PsychoJS-build) with a build of the current version of the master branch of the PsychoJS library to the stager. 
3. [Runs all tests](Overview-of-e2e-tests) via BrowserStack on all platforms, uploading test logs to the stager. To circumvent job time limits (max 4 hours per job), each test is performed as separate job. The logs can be identified as follows:
    * **branch** is `master`
    * **testrun** is `all_devices`
    * **test** is the name of a test
4. Finally, the [test logs](Organization-of-e2e-test-logs) of each testrun are combined into a single test log, which is uploaded to the stager at [https://staging.psychopy.org/report/master/all_devices/](https://staging.psychopy.org/report/master/all_devices/)

The workflow is triggered in two ways:
* Automatically every Sunday morning
* Manually via GitHub Actions

Some of the scripts in `./test/cli` serve mainly to support this Workflow, namely: `deleteLogs.cjs`, `joinReport.cjs`, `printTests.cjs`, and `syncWithGitHub.cjs`.