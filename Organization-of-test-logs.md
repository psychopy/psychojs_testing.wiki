_[Home](Home) - [Test organization](Home#test-organization) - Organization of test logs_

***

You've got the following sets of test logs at your disposal:
* Test logs produced by your test in JSON format 
* Test logs on BrowserStack (if you ran your tests via Browserstack)

For WebDriverIO tests there are some additional logs available:
* WebdriverIO warnings in `./results/logs_wdio`; if a test failed to produce any logs, these warnings might help diagnose the issue
* If you ran a local Selenium server, server warnings are logged in `./results/logs_selenium`

Test logs stored on BrowserStack and the stager are periodically cleaned up. See the section "Cleaning up testlogs" below.

# Test logs produced by your test
## Raw test logs
For WebdriverIO tests, test logs are produced by the [WebDriverIO JSON reporter](https://webdriver.io/docs/wdio-json-reporter.html) in the directory `./results/logs_json`. For Karma tests, test logs are produced by the [karma-json-reporter](https://github.com/douglasduteil/karma-json-reporter) in the directory `./results/logs_karma`. These test logs are JSON files that contain entries for all tests that have been passed. In the case of a failed test, they contain one more entries showing which assertion failed as well as an error message. 

## Aggregated test logs
When a testrun has completed, the  module `./scripts/shared/ReportSummarizer.cjs` combines and aggretates the logs of the JSON reporter into aggregated files. For WebdriverIO, these files are stored in `./results/processed_logs/`. For Karma, these files are stored in `./results/logs_karma`. In some WebdriverIO cases an empty JSON logfile may be produced, or no logfile at all. This can happen, for example, when a BrowserStack session could not be initialized. In these cases, a special set of entries are added to the processed logs, using the capability_ids `none_1`, `none_2` etc. One entry registers the platform, while a second entry has spec `process_logs`, state `failed`, and message `Could not process JSON logs`.

The following aggregated logs are produced:
* `report.csv` and `report.json`. These contain the most important information of the JSON reporter logs in a tabular format. The files have one row per test or custom log entry.
* `summary.csv` and `summary.json`. These contain a summary with one row per platform.
* `failed.csv` and `failed.json`. One row for each testruns in which one or more tests have failed. For test run via BrowserStack, log_url takes you to the BrowserStack logs of that testrun.
* `combined_report.xlsx`. A spreadsheet with worksheets for report, summary, and failed.

## Uploading test logs to stager
If `--uploadResults` is enabled for a testrun (see  [CLI options](Test-script-CLI-options)), then the content of the testlogs is uploaded to the stager. On the stager, they will be available in `report_wdio/<branch>/<testrun>/<test>` for WebdriverIO tests, and in `report_karma/<branch>/<testrun>/<test>` for Karma tests. That directory will contain all the testlogs, as well as any screenshots (see [Visual regression testing of screenshots](Visual-regression-testing-of-screenshots)).

# BrowserStack logs
If you're running tests via BrowserStack, test logs are also available in the [Dashboard of BrowserStack Automate](https://automate.browserstack.com/dashboard). These logs are organized in builds whose names have the form: `<branch>:<testrun>:<test>`. For WebdriverIO tests, the logs belong to a BrowserStack project `PsychoJS_wdio` and for Karma tests `PsychoJS_karma`.
The logs contain:
* A video of the testrun
* For WebdriverIO: Selenium/Appium logs
* For WebdriverIO: Screenshots whenever a Selenium/Appium action encountered an issue

# Cleaning up test logs
* At the start of a testrun, all the local test logs are deleted. The logs of the current branch, testrun, and test, are also deleted from BrowserStack and the stager. 
* Every Sunday, the test logs on Browserstack and the stager are cleaned up via the [Github Workflow](Github-Workflows) "test all_devices". This means that all logs are deleted, except those whose branches match one of the options below:
  * A matching branch exists in the PsychoJS repo
  * The branch is named `alain`, `sotiri`, or `thomas`