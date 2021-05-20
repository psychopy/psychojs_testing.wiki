_[Home](Home) - [WebdriverIO testing](Home#webdriverio-testing) - Deploying the test experiments with a PsychoJS build_

***

# Overview
When the PsychoJS code base is changed and rebuilt, the test experiments need to be deployed with the newest PsychoJS build. This can be done with the following script:

`node scripts/cli/deployExperiments.cjs`

* The script will look for experiments that have been [compiled from psyexp to JS](Compiling-the-test-experiments-from-psyexp-to-JS) in the directory `./compiled_experiments/`
* The deployed experiments will be stored in `./deployed_experiments`
* To deploy experiments that are associated with a particular label, specify a value for the [label CLI option](Testrun-CLI-options]
* To upload the deployed experiments to the PsychoPy stager add the CLI option `--uploadExperiments` and specify a value for the [`--branch` CLI option](Testrun-CLI-options). The experiments will be uploaded to `https://staging.psychopy.org/experiments/<branch>`. *Note this requires features only available to the PsychoPy/PsychoJS team* 
* By default, if a test requires the calibration experiment, the calibration experiment will be deployed as well. You can disable this via `--nocalibration`

# Examples

## Example 1
Deploy the experiments associated with the label `wdio_img`.

`node scripts/cli/deployExperiments.cjs --label wdio_img`

## Example 2
*This example requires features only available to the PsychoPy/PsychoJS team* 

Deploy the experiments associated with the label `wdio_img` to `https://staging.psychopy.org/experiments/thomas/`.

`node scripts/cli/deployExperiments.cjs --label wdio_img --uploadExperiments --branch thomas`
