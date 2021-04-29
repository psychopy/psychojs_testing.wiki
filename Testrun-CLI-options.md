_[Home](Home) - [Test organization](Home#test-organization) - Testrun CLI options_

***

The table below shows the CLI options that can be used to configure a testrun. The table has the following columns:
* **Name.** Name of CLI option
* **wdio.** Whether for [WebdriverIO testruns](WebdriverIO-testing) this option is required (+), optional (-), sometimes required (?), or not supported (x).
* **karma.** Whether for [Karma testruns](Karma-testing) this option is required (+), optional (-), sometimes required (?), or not supported (x).
* **Description.** What the option does, what valid values are, and if there are alternative methods for specifying a value. If the option is optional, what the default value. If the option is required only sometimes, it lists under which circumstances it is required. 

Name | wdio | karma | Description 
:--- | :--: | :--: | :--- | 
`--server` | + | + | Selenium/Appium server that controls the web-browser. Use `bs` for BrowserStack and `local` for local server. If tests are run via BrowserStack, [additional logs](Organization-of-test-logs) are available in their dashboard, and `--url` should point to a publicly accessible URL, such as the stager or Pavlovia. *The `bs` option requires features only available to the PsychoPy/PsychoJS team* 
`--label` | + | + | Which test to execute. See [Overview of WebdriverIO tests](Overview-of-WebdriverIO-tests). Label is part of the build/directory name used to [organize logs](Organization-of-test-logs) on BrowserStack and stager. Can be any string with `*` and `.` wildcards.
`--url` | + | x | URL where test-experiments are hosted. The URL can have four values: (1) `stager` is interpreted as `https://staging.psychopy.org/<branch>/{{experiment}}`, (2) `local` is interpreted as `https://staging.psychopy.org/{{experiment}}`, and (3) `pavlovia` uses the `pavlovia_url` in the config.json file of a test-experiment. (4) Any other value is interpreted as a URL. For all cases `{{experiment}}` is replaced by the path to the current test experiment.
`--branch` | ? | ? | Branch is part of the build/directory name used to [organize test logs](Organization-of-test-logs) on BrowserStack and stager, and branch is part of the default URL where a WebdriverIO test looks for test experiments on the staging server. Required if `--uploadReport`, `--server bs` or `--url stager`. Can be any string, but characters that are not letters, numbers, dots, and underscores, are filtered out. Alternatively, branch can be specified via `GITHUB_REF` environment variable.
`--platform` | ? | ? | [Platforms](Platform-naming-scheme) to run tests on. Can be any string with `*` and `.` wildcards. Required if `--server bs`.
`--uploadReport` | - | - | Upload test logs to PsychoPy's stager. Disabled by default; add this CLI option to enable.
`--subset` | - | - | Only run the tests on a subset of [pre-specified platforms](Platform-subset-list). Disabled by default; add this CLI option to enable
`--testrun` | - | - | Testrun is part of the build/directory name used to [organize logs](Organization-of-test-logs) on BrowserStack and stager. By default testrun has the same value as label. Can be any string, but characters that are not letters, numbers, dots, and underscores, are filtered out.

Notes:
* Connecting to BrowserStack requires the environment variables BROWSERSTACK_USER and BROWSERSTACK_ACCESSKEY. See [Seting up a Selenium or Appium server](Setting-up-a-Selenium-or-Appium-server)
* Uploading reports to the stager requires the environment variables STAGING_PORT, STAGING_USERNAME, and STAGING_PASSWORD.
* A set of standard [WebDriverIO CLI options](https://webdriver.io/docs/clioptions.html) and [Karma CLI options](http://karma-runner.github.io/6.1/config/configuration-file.html) are available for their respective tests.