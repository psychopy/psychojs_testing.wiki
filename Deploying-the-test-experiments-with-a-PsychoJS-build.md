_[Home](Home) - [WebdriverIO testing](WebdriverIO-testing) - Deploying the test experiments with a PsychoJS build_

***

# Overview
When the PsychoJS code base is changed and rebuilt, the test experiments need to be deployed with the newest PsychoJS build. This can be done with the following script:

`node tests/cli/deployExperiments.cjs --label *`

* The script will look for experiments that have been [compiled from psyexp to JS](Compiling-the-test-experiments-from-psyexp-to-JS) in the directory `./tests/staging/`
* To only deploy experiments that are associated with a particular label, specify a value for the [label CLI option](Testrun-CLI-options]
* To upload the deployed experiments to the PsychoPy stager add the CLI option `--uploadExperiments` and specify a value for the [`--branch` CLI option](Testrun-CLI-options). The experiments will be uploaded to `https://staging.psychopy.org/experiments/html/<branch>`. Uploading to the PsychoPy stager requires the environment variables STAGING_PORT, STAGING_USERNAME, and STAGING_PASSWORD, having the correct values.

# Examples

## Example 1
Deploy the experiments associated with the label `wdio_img` to `https://staging.psychopy.org/experiments/html/thomas/`

`node tests/cli/deployExperiments.cjs --label wdio_img --uploadExperiments --branch thomas`
