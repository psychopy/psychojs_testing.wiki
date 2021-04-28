_[Home](Home) - [WebdriverIO testing](WebdriverIO-testing) - Compiling the test experiments from psyexp to JS_

***

When PsychoPy changes the way experiments are compiled from pyexp to JS, the test experiments need to be recompiled. This can be done with the following script:

`node tests/cli/compileExperiments.cjs --label *`

* The compiled experiments will be available in `./tests/staging/`
* To only compile experiments that are associated with a particular label, specify a value for the [label CLI option](Testrun-CLI-options]
* Besides the PsychoJS repo, this script requires a local copy of the [PsychoPy repo](https://github.com/psychopy/psychopy). The environment PSYCHOPY_PATH should point to the root directory of your local copy of the PsychoPy repo.

Compilation can also be performed online via the GitHub workflow [compile_psyexp_to_js](https://github.com/tpronk/e2e_robot/blob/master/.github/workflows/compile_psyexp_to_js.yaml)

# Examples

## Example 1
Only compile the experiments associated with the label `wdio_img`

`node tests/cli/compileExperiments.cjs --label wdio_img`