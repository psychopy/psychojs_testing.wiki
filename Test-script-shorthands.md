_[Home](Home) - Test script shorthands_

***

# Overview
The command below compiles the PsychoJS library, deploy test experiments (insofar required), and run the tests, all in one go. It can be configured via [Testrun CLI options](Testrun-CLI-options), the [deployExperiments CLI options](Deploying-the-test-experiments-with-a-PsychoJS-build), and these CLI options:
* `--skiptests` Only build and deploy, but don't run any tests
* `--beep` Play a beep when the command had finished

`node test.cjs`

# Steps executed
1. Build the PsychoJS library: `npm run build:css && npm run build:js`
2. Perform any Karma tests that match the `label` CLI option.
3. Deploy test experiments for any WebdriverIO tests that match the `label` CLI option.
4. Perform any WebdriverIO tests that match the `label` CLI option.

# Examples
## Example 1
Run a test with the following settings:
* Compile the PsychoJS library
* Deploy the test-experiments that match the label "wdio_img" to the stager
* Use the local Selenium sever
* Use the local web-server

`node test.cjs --server local --url local --label wdio_img `

This use case also has a "super-shorthand command":

`npm start karma_formattedString`

## Example 2
*Note this test requires features only available to the PsychoPy/PsychoJS team*

Run a test with the following settings:
* Compile the PsychoJS library
* Deploy the test-experiments that match the label "all" to the stager
* Use BrowserStack as Selenium/Appium server
* Use the stager as web-server (with experiments hosted at the URL `https://staging.psychopy.org/experiments/<branch>/{{experiment}}`)
* Run tests that match the label "all"
* Use thomas as name for the branch
* Use my_testrun as name for the testrun
* Run the tests on each platform that is part of the platform subset
* Upload the testlogs to the PsychoPy staging server, where they will be available at `https://staging.psychopy.org/report_wdio/thomas/my_testrun/` and `https://staging.psychopy.org/report_karma/thomas/my_testrun/`

`node test.cjs --platform * --subset --server bs --branch thomas --testrun my_testrun --url stager --uploadExperiments --uploadResults --label all`

