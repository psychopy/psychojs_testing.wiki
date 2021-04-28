_[Home](Home) - [WebdriverIO testing](WebdriverIO-testing) - [Running WebdriverIO tests](Running-WebdriverIO-tests) - Starting a WebdriverIO testrun_

***

# Overview
A WebdriverIO testrun can be started via the command below, with a set of [CLI options (or environment variables)](Testrun-CLI-options) for configuring the testrun.

`npx wdio tests/shared/wdio.conf.cjs`

# Examples
## Example 1
Run all tests via a local Selenium server, with experiments hosted on a local web-server (at the URL `http://localhost/psychojs/{{experiment}}`).

`npx wdio tests/shared/wdio.conf.cjs --server local --url local --label *`

## Example 2
Run all tests via BrowserStack, on all platforms supported by BrowserStack, with branch having the value "thomas". Experiments are assumed to be hosted on Pavlovia, so their URLs are obtained via the `pavlovia_url` property in the `config.json` file of each test. 

`npx wdio tests/shared/wdio.conf.cjs --server bs --url pavlovia --label * --branch thomas --platform *`

## Example 3
Run a test with the following settings:
* Via BrowserStack
* Using the stager as web-server (with experiments hosted at the URL `https://staging.psychopy.org/experiments/html/<branch>/{{experiment}}`)
* Run only the wdio_img test 
* Use thomas as name for the branch
* Run the tests on each Windows 10 web-browser that is supported by BrowserStack
* Use test1 as name for the testrun
* Upload the testlogs to the PsychoPy staging server, where they will be available at `https://staging.psychopy.org/report/<branch>/test1/wdio_img`

`npx wdio tests/shared/wdio.conf.cjs --server bs --url stager --label wdio_img --branch thomas --platform Windows*10* --testrun test1 --uploadReport`
