_[Home](Home) - [WebdriverIO testing](WebdriverIO-testing) - [Running WebdriverIO tests](Running-WebdriverIO-tests) - Setting up a Selenium or Appium server_

***

# Overview
There are two ways to set up a server that operates a web-browser for you: a local Selenium server or the BrowserStack Selenium/Appium server.

# Setting up a local Selenium server
Installation of the PsychoJS repo comes with a [Selenium Standalone service](https://webdriver.io/docs/selenium-standalone-service.html) that includes drivers for Chrome and Firefox. However, you might need to update `./test/wdio.conf.js` to have the driver version numbers match the versions of Chrome and Firefox that are installed on your device. Installing drivers for Safari and Edge requires some manual steps, which are outlined below.

## Installing a Safari driver
Note that Safari is not supported by the Selenium Standalone Service. For Safari, see explanation on how to enable its webdriver [here](https://developer.apple.com/documentation/webkit/testing_with_webdriver_in_safari#overview). 

## Installing an Edge driver
Edge was tricky to get to work. A workaround (as described [here](https://eyeontesting.com/answers/microsoft-edge-browser-and-uft-1254/#gsc.tab=0) is downloading the Edge driver; renaming it to MicrosoftWebDriver.exe, then starting the server via: `webdriver-manager start`. However, this workaround caused issues with Edge reporting errors after rebooting my computer. Hence, I recommend not to apply this workaround, but use BrowserStack instead.

# Setting up BrowserStack
The PsychoJS team already has a BrowserStack team that you can join. To have the PsychoJS testing framework connect to BrowserStack:
1. Store your Browserstack username in a system environment variable named BROWSERSTACK_USER 
2. Store your Browserstack Automate access key (found on [this page](https://www.browserstack.com/accounts/settings) in a system environment variable named BROWSERSTACK_ACCESSKEY