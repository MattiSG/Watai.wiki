Libraries
=========

WebDriver
---------

The chosen implementation for WebDriver is the [official WebDriverJS](https://code.google.com/p/selenium/wiki/WebDriverJs), for the very good reason that it is the official one.

CLI
---

The RunnerCLI uses CLI animation for spinners, for example. That code was mostly taken from Mocha, as attributed.

Libraries such as [cli](https://github.com/chriso/cli/) or [Celeri](https://github.com/crcn/celeri) could be used instead. However, they are mostly focused on input rather than output, while Watai is not so concerned with user input. Moreover, Celeri's spinner is much uglier than Mocha's (`[\]` vs `◜`).
