_Home_

***

# Table of contents

* **[Installation](Installation).** Step-by-step guide for installing psychojs_testing and associated repos.
  * **[Setting up a Selenium or Appium server](Setting-up-a-Selenium-or-Appium-server).** Setting up your own Selenium/Appium server if you need more than is provided out-of-the-box.
* **[Test script shorthands](wiki/Test-script-shorthands).** Shorthand command that compiles the PsychoJS library, deploys test experiments (insofar required), and runs the tests, all in one go.
* **[Karma testing](wiki/Karma-testing).** Learn how to create a new unit/integration via Karma and run it. .
* **[WebdriverIO testing](wiki/WebdriverIO-testing).** Learn how to create a new end-to-end test via WebdriverIO and run it.
  * **[Compiling the test experiments from psyexp to JS](Compiling-the-test-experiments-from-psyexp-to-JS).** Needed if you built a new WebdriverIO test or if PsychoPy underwent an important update.
  * **[Deploying the test experiments with a PsychoJS build](Deploying-the-test-experiments-with-a-PsychoJS-build).** How to deploy a JS test-experiment with a build of the PsychoJS library.
  * **[Creating a new WebdriverIO test](Creating-a-new-WebdriverIO-test).** General introduction into creating a new WebdriverIO test.
    * **[Creating a new test experiment](Creating-a-new-test-experiment)**
    * **[Creating a new test bot](Creating-a-new-test-bot)**
    * **[Using SharedBehaviors](Using-SharedBehaviors)**
    * **[Using custom browser commands](Using-custom-browser-commands)**
    * **[Visual regression testing of screenshots](Visual-regression-testing-of-screenshots)**
  * [Starting an WebdriverIO testrun](Starting-an-WebdriverIO-testrun), can be merged with [Starting an WebdriverIO testrun](Starting-an-WebdriverIO-testrun)
  * [Technology and design of PsychoJS WebdriverIO tests](Technology-and-design-of-PsychoJS-WebdriverIO-tests)
* **[Test organization](wiki/Test-organization).** About naming schemes of platforms and test logs (that apply both to Karma and WebDriverIO tests).
  * [Test configuration file](Test-configuration-file)
  * [Platform naming scheme](Platform-naming-scheme)
  * [Platform subset list](Platform-subset-list)
  * [Organization of test logs](Organization-of-test-logs)
* **[Github Workflows](wiki/Github-Workflows).** About running tests via GitHub virtual machines.
* **[Overview of tests](wiki/Overview-of-tests).** An overview of available tests.