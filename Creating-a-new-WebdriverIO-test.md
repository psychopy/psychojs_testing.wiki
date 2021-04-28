_[Home](Home) - [WebdriverIO testing](WebdriverIO-testing) - Creating a new WebdriverIO test_

***
Each WebdriverIO test should be in a separate subdirectory that contains at least three files (for an example, see [tests/wdio/wdio_img](https://github.com/tpronk/e2e_robot/tree/master/tests/wdio/wdio_img)):
1. A PsychoPy test experiment. See [Creating a new test experiment](Creating-a-new-test-experiment)
2. A testscript that takes part in your test experiment. See [Creating a new WebdriverIO testscript](Creating-a-new-WebdriverIO-testscript)
3. A [test configuration file](Test-configuration-file) that describes your test.

The PsychoJS testing framework adds some features to make it easier to test PsychoJS experiments:
* [Using SharedBehaviors](Using-SharedBehaviors)
* [Using custom browser commands](Using-custom-browser-commands)
* [Visual regression testing of screenshots](Visual-regression-testing-of-screenshots)

Once your WebdriverIO test is ready, you can add it to our test batch. See [Overview of WebdriverIO tests](Overview-of-WebdriverIO-tests)