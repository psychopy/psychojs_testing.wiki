_[Home](Home) - [WebdriverIO testing](Home#webdriverio-testing) - [Creating a new WebdriverIO test](Creating-a-new-WebdriverIO-test) - Using custom browser commands_

***
The configuration file in `scripts/shared/wdio.conf.cjs` adds a couple of custom commands of the browser object. The most important of these are described below.

# Constructing the test experiment URL
* `browser.getExperimentUrl()` Constructs the test experiment URL based on the testrun `--url` [CLI option](Testrun-CLI-options)

# Information about the browser and Selenium/Appium server
* `browser.getOsName()` Operating system that test is running on: OS X, Windows, Android, or iOS
* `browser.getDeviceName()` Device that test is running on; only defined for mobile devices
* `browser.getPlatformName()` Platform name. For its format, see [Platform naming scheme](Platform-naming-scheme)
* `browser.getPointerType()` Returns "touch" on mobile or "mouse" on desktop
* `browser.getResolution()` Returns the resolution of the device screen in hardware pixels
* `browser.runningLocal()` Returns true if running a local Selenium server, or false if running on BrowserStack. See [Setting up a Selenium or Appium server](Setting-up-a-Selenium-or-Appium-server)

# Additional features
* For taking screenshots and performing visual regression tests, see [Visual regression testing of screenshots](Visual-regression-testing-of-screenshots)
* For adding custom entries to test logs, use `browser.logAdd(key, value)`. For more information, see [Organization of test logs](Organization-of-test-logs)
