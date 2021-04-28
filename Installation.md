Below is a step-by-step guide on installing psychojs_testing in two parts:

# General Installation
The steps below are for any developer that would like to run tests of psychojs and/or create new tests.

## Install this repo
1. Clone the [psychojs_testing repo](https://github.com/psychopy/psychojs_testing) to your hard drive
2. Go to its root folder and run `npm install`

## Install PsychoJS
This is required for both Karma and WebdriverIO tests.
1. Clone and install the [PsychoJS repo](https://github.com/psychopy/psychojs)
2. Create an environment variable PSYCHOJS_PATH that points to the directory you cloned PsychoJS into

## Install PsychoPy
This is required for compiling test-experiments to PsychoJS, which you'll need if you've developed your own WebdriverIO test:
* Clone and install the [PsychoPy repo](https://github.com/psychopy/psychopy). 
* Create an environment variable PSYCHOPY_PATH that points to the directory you cloned PsychoPy into. 

## Install a local webserver
To perform a WebDriverIO (end-to-end) test, you'll need to host the experiments on a web-server. The easiest approach is setting up a local webserver:
* Install a web-server, such as [WampServer](https://en.wikipedia.org/wiki/WampServer) for Windows (2do: guides for MacOS and Linux)
* Set up an alias from `http://localhost/psychojs` to the directory `deployed_experiments` in your clone of the psychojs_testing repo (for example `/my_repos/psychojs_testing/deployed_experiments`

## Set up a Selenium/Appium server
To perform a WebDriverIO (end-to-end) test, you'll need a Selenium/Appium server. Installation of the psychojs_testing comes with a built-in [Selenium Standalone service](https://webdriver.io/docs/selenium-standalone-service.html) that includes drivers for Chrome and Firefox. If this doesn't work out-of-the-box, or if you'd like to test on on Edge and Safari as well, see [Setting up a Selenium or Appium server](Setting-up-a-Selenium-or-Appium-server).
