_[Home](Home) - [WebdriverIO testing](WebdriverIO-testing) - [Creating a new WebdriverIO test](Creating-a-new-WebdriverIO-test) - Creating a new WebdriverIO testscript_

***

# General guidelines
To get started, see this existing test: [tests/wdio/wdio_img](https://github.com/tpronk/e2e_robot/tree/master/tests/wdio/wdio_img)
* Give your testscript the same name as your test experiment, for example `e2e_img.cjs`
* Save your testscript in same directory as where your test experiment is: `./test/tests_e2e`
* Have your testscript import `../shared/SharedBehaviors.cjs`
* The testing testscript should be a CommonJS module that exports a function `run` which accepts one argument: `calibration`

# Available features
Inside of your testscript, you've got the following features at your disposal:
* The [WebDriverIO API](https://webdriver.io/docs/api.html) for sending commands to a web-browser. Since PsychoJS draws stimuli via a canvas, most functions for element selection can't be used, but function of the browser object can be used. 
* The [jasmine API](https://jasmine.github.io/api/edge/global) for making assertions.
* [SharedBehaviors](Using-SharedBehaviors) takes care of behavior commonly required when testing a PsychoJS experiment.
* [Custom browser commands](Using-custom-browser-commands) takes care of tasks commonly required when testing a PsychoJS experiment.