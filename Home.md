_Home_

***

# Installation
## Install this repo
1. Clone the [psychojs_testing repo](https://github.com/psychopy/psychojs_testing) to your hard drive
2. Go to its root folder and run `npm install`
## Install PsychoJS
To run karma (unit/integration) tests:
1. Clone and install the [PsychoJS repo](https://github.com/psychopy/psychojs)
2. Create an environment variable PSYCHOJS_PATH that points to the directory you cloned PsychoJS into
## Install PsychoPy
To compile test-experiments for the WebdriverIO (end-to-end) tests:
* Clone and install the [PsychoPy repo](https://github.com/psychopy/psychopy). 
* Create an environment variable PSYCHOPY_PATH that points to the directory you cloned PsychoPy into. 
## Install a local webserver
To perform a WebDriverIO (end-to-end) test you'll need to host the experiments on a web-server. The easiest approach is setting up a local webserver:
* Install a web-server, such as [WampServer](https://en.wikipedia.org/wiki/WampServer) for Windows (2do: guides for MacOS and Linux)
* Set up an alias from `http://localhost/psychojs` to the directory `deployed_experiments` in your clone of the psychojs_testing repo (for example `/my_repos/psychojs_testing/deployed_experiments`

# Testing PsychoJS
* For unit and integration tests of the PsychoJS library see [Karma testing](wiki/Karma-testing).
* For automated (end-to-end) tests of PsychoJS experiments, see [WebdriverIO testing](wiki/WebdriverIO-testing).
* For naming schemes of platforms and test logs (that apply both to Karma and WebDriverIO tests) [Test organization](wiki/Test-organization).
* For running tests via GitHub virtual machines, see [Github Workflows](wiki/Github-Workflows)
* For shorthand commands that compile the PsychoJS library, deploy test experiments (insofar required), and run the tests, all in one go, see [Test script shorthands](wiki/Test-script-shorthands)
* For an overview of available test, see [Overview of tests](wiki/Overview-of-tests)