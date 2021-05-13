_[Home](Home) - [WebdriverIO testing](Home#webdriverio-testing) - Technology and design of PsychoJS WebdriverIO tests_

***

WebdriverIO testing can have quite some quirks, which is compounded by the fact that experiment software such as PsychoJS acts differently than a standard web-page. Below we list some technological and design considerations underlying our approach to WebdriverIO testing.

# Interacting with an HTML canvas
PsychoJS presents stimuli and records responses via a `canvas` HTML element, so the options to use DOM selectors for interactions are relatively limited. Instead, one can use Actions. Both [Selenium](https://w3c.github.io/webdriver/#actions) and [Appium](https://appium.io/docs/en/commands/interactions/actions/) have a similar API for implementing Actions. However, there are some nuances in how they are supported on the different OSs:
- For Windows, Mac OS, and Android, I found that using the `canvas` element as `origin` for a `pointerMove` Action was more robust than using the `viewport` as `origin`.
- For iOS, I found that using the `canvas` element as `origin` for a `pointerMove` Action was not supported, but using the `viewport` as `origin` worked robustly.

Useful links:
- [Webdriver specs](https://github.com/jlipps/simple-wd-spec#perform-actions) for examples of how to use them in WebdriverIO) for browser.performActions, which also includes some examples.
- [Codes for special keyboard keys](https://www.selenium.dev/selenium/docs/api/py/webdriver/selenium.webdriver.common.keys.html)

Since the coordinate system for Actions can vary between platforms, we developed a calibration procedure that maps PsychoJS coordinates to Action coordinates.

# Making Screenshots
There are multiple ways of making screenshots of a canvas, but none is ideal:
- One approach is by enabling debug mode as a [Browserstack capability](https://www.browserstack.com/automate/capabilities). In this case, screenshots are made on an OS level, recording the whole screen of the device, including all user interface elements. These screenshots can then be obtained via BrowserStack's REST API. However, I found that this did not work consistently; occassionally, screenshots were not available.
- Another approach is converting the [canvas to a data URI](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/toDataURL). However, this did not work consistently; some browsers delivered a screenshot, but some did not.
- The most consistent method I have found so far is via an [in-browser screenshot](https://webdriver.io/docs/api/webdriver.html#takescreenshot). This consistently delivered screenshots on all platforms except for Safari on MacOS X; a separate test revealed that the Safari Driver does not support screenshots of PIXI the canvas, neither when rendering via WebGL or via canvas.
Moreover, there were some differences in what these screenshots contained. Windows, MacOS, and Android, delivered a screenshot of the browser viewport, but iOS delivered a screenshot of the whole screen, including GUI elements. I have not examined whether this is related to web pages being displayed full-screen or not.

# Handling network time-outs
BrowserStack's open source subscription allows for 5 instances to run simultaneously, as can be specified in `wdio.conf.cjs` via `maxInstances`. However, due to network hickups, requests from the testing script may arrive at the BroswerStack server; acknowledgment of the request not being received by the testing script; being resent; and thus exceeding BrowserStack's limit of 5 instances. I found that setting `maxInstances` to 3 is a relatively safe number for preventing this issue.

# Speeding up testruns
There are two factors that can cause PsychoJS test-runs to be relatively slow: Firstly, tests that require precise pointer interactions need to be preceded by a calibration procedure. Secondly, for each spec file, WebdriverIO starts up a separate session. Starting up a new session can take a while, especially on mobile devices. To speed up test-runs, tests are bundled into a single spec file called `test/specs/all_tests.cjs`. This spec file first executes the calibration procedure, then executes each test, by calling each function specified in `SharedBehaviors.tests` with the calibration results as its first argument. This is the default behavior of `WebdriverIO_robot`.

# Registering screen resolution
The custom browser command `browers.getResolution` is implemented as follows:
- **Windows and MacOS.** Screen resolution can be specified and obtained via the BrowserStack capability `bstack:options.resolution`.
- **Android.** Screen resolution can be obtained during a test run via `browser.capabilities.deviceScreenSize`.
- **iOS** Screen resolution cannot be specified nor obtained, so I added a mapping of iOS platforms to screen resolutions.

# WebDriverIO test-runner workaround
The configuration for the WebdriverIO test-runner (./test/wdio.conf.cjs) contains test configuration as well as a number of hooks. Some hooks are triggered once before the all of the test-runs and once after, so they can be used for cleaning up and post-processing purposes. However, the hooks cannot be used to alter the configuration of the test-runner. The configuration of the test-runner is in part determined by requesting BrowserStack capabilities from their REST API. To prevent each test-run of requesting all of the capabilities, the capabilities are stored in a local cache file; if this cache file exists, then no further requests are made to BrowserStack's REST API. When running multiple concurrent test-runs, the first batch of concurrent test-runs will make requests to BrowserStack's REST API, but successive test-runs will use the cached file.
