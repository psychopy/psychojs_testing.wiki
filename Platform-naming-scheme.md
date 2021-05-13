_[Home](Home) - [Test organization](Home#test-organization)- Platform naming scheme_

***

Device capabilities can be obtained during a test run by accessing `browser.capabilities`. However, this doesn't consistently return all the capabilities that we would like to log. Hence, we added a custom command `browser.getPlatformName()`. For a list of platforms that can be selected on Browserstack see the [Platform list](Platform-list).

The format of platform depends on whether the test is run via a local Selenium server/testrunner, or via Browserstack: 
   - **Local Selenium server** `local_local_<browserName>_local`. For example: `local_local_Chrome_local`
   - **BrowserStack: Desktop/laptop.** `<os>_<osVersion>_<browserName>_<browserVersion>`. For example: `Windows_10_Chrome_latest`
   - **BrowserStack: Mobile.** `<os>_<osVersion>_<device>_<browserName>`. For example: `iOS_13_iPhone SE 2020_iPhone`