_[Home](Home) - [WebdriverIO testing](WebdriverIO-testing) - [Creating a new WebdriverIO test](Creating-a-new-WebdriverIO-test) - Creating a new test experiment_

***

# General guidelines
To get started, see this existing test: [tests/wdio/wdio_img](https://github.com/tpronk/e2e_robot/tree/master/tests/wdio/wdio_img)
* Create your experiment via the PsychoPy Builder
* Pick a name for your experiment that starts with "wdio_", for example "wdio_img"
* Use the same name for the directory that contains your test experiment
* Store any resources included in your experiment in a subdirectory "resources"
* In Experiment Settings, Basic tab, pick the empty option for Use PsychoPy Version (so that it's always compiled to the latest verison)
* In Experiment Settings, Online Tab, ensure that Output path is empty
* The first routine of your experiment should wait for a click before continuing. This allows the test-script to wait for any notifications to disappear after the experiment entered full-screen mode. I recommend to present text in the first routine that explains what your experiment should do, so that your experiment can also easily be tested manually. 
* You can inform your testing script that it should do something via the data-report attribute of the document body. To achieve this, add code components that execute JS statements like this one: `document.body.setAttribute('data-report', 'intro_trial');`
* Any graphics that you'd like to check via a visual regression test should be surrounded by a red rectangle; give it fill color `$[1,-1,-1]`

# Compiling your test experiment from psyexp to JS
You can compile your experiment via the PsychoPy Builder. For bulk compilation of multiple experiments, see [Compiling the test experiments from psyexp to JS](Compiling-the-test-experiments-from-psyexp-to-JS)

# Deploying your test experiment
You've got three options for deploying your experiment:
* **Local webserver.** See the `--url local` [CLI option](Testrun-CLI-options)
* **Pavlovia** See the `--url pavlovia` [CLI option](Testrun-CLI-options)
* **PsychoPy Stager** See the `--url stager` [CLI option](Testrun-CLI-options)
