_[Home](Home) - [WebdriverIO testing](WebdriverIO-testing) - [Creating a new WebdriverIO test](Creating-a-new-WebdriverIO-test) - Visual regression testing of screenshots_

***

# Taking screenshots
The custom browser command `browser.writeScreenshot(screenshotName)` stores an in-browser screenshot as PNG file into `./tests/results/<test path>/screenshots_raw`. The filename of the screenshot is `<screenshotName>#<platform>.PNG`. See [Platform naming scheme](Platform-naming-scheme).

# Performing a visual regression test
The custom browser command `browser.compareScreenshot(screenshotName)` does the same as `writeScreenshot`, but also tries to perform a visual regression test using the module `./tests/shared/VisualRegressor.cjs`. The visual regression takes place as follows:
1. First, it looks whether a reference image names `screenshotName` is available in a subdirectory `references` of the directory where the test is at. For an example, see [tests/wdio/wdio_img](https://github.com/tpronk/e2e_robot/tree/master/tests/wdio/wdio_img). If so, it continues to the next step.
2. For extracting the actual graphics on the PsychoJS canvas, and so excluding any of the grey background or browser user interface elements, the graphics should be surrounded by a red rectangle (RGB[255,0,0], fillcolor $[1,-1,-1]). This rectangle is cut out and stored in `./tests/results/<test path>/screenshots_cutout`.
3. The cutout is resized to have the same dimensions as its reference image. The resized cutout is stored in `./tests/results/<test path>/screenshots_scaled`.
4. Finally, the resized cutout is compared with the reference image, by calculating the RMS of the difference in RGB values of each pixel. There are separate repos illustrating a [JavaScript](https://github.com/tpronk/img_compare_js) and [Python](https://github.com/tpronk/img_compare_py) implementation of the RMS difference measure.
5. The RMS value is returned, so it can be used in an assertion.

# Visual regression counter-examples
The VisualRegressor module contains some code for testing RMS distributions via a set of counter-examples. This code is still from an older iteration of the module and not functional at the moment.
