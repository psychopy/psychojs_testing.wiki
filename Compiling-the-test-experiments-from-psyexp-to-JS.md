_[Home](Home) - [WebdriverIO testing](Home#webdriverio-testing) - Compiling the test experiments from psyexp to JS_

***

To compile an experiment from psyexp to JS, run the following command::

`node scripts/cli/compileExperiments.cjs`

* The compiled experiments will be available in `./compiled_experiments/`
* To only compile experiments that are associated with a particular label, specify a value for the [label CLI option](Testrun-CLI-options]

# Examples

## Example 1
Compile the experiments associated with the label `wdio_img`

`node scripts/cli/compileExperiments.cjs --label wdio_img`