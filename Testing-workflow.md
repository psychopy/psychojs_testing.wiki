_[Home](Home) - [Test organization](Home#test-organization) - Testing workflow_

***

The diagrams below show the general testing workflow. 

* The light grey boxes represent the different steps of the workflow, with in parentheses relevant [CLI options](Test-script-shorthands#shorthands-for-automated-testing).
* The dark grey boxes represent the files involved in each step, arrows showing which files are consumed and produced.
* Boxes with a dashed outline show steps that may be skipped. For instance, uploading files and results to the Stager is only required when running tests via BrowserStack.
* The left diagram represents the [WebDriverIO](webdriverio-testing) (i.e. end-to-end) testing workflow, while the right diagram represents the [Karma](Karma-testing) (i.e. unit/integration) testing workflow.

[[/images/workflow.png|Diagrams of WebdriverIO and Karma workflows]]