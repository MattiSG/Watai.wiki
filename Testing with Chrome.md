Using Watai with Google Chrome
==============================

To test with Chrome, you will need to install another utility, `chromedriver`, to bridge the Selenium server to Google Chrome.

Benefits
--------

1. _Much_ faster browser start and faster browsing mean faster tests.
2. WebKit-based browser, hence allows testing for the WebKit family.

Installation
------------

### Under OS X with Homebrew ###

Too easy:

	brew install chromedriver

### Others ###

1. Download the proper precompiled version for your platform from [ChromeDriver’s downloads](http://code.google.com/p/chromedriver/downloads/list).
2. Make the downloaded file executable (`chmod a+x path/to/chromedriver`).
3. Place the downloaded executable in your `PATH` (`mv path/to/chromedriver /usr/local/bin` for example, for Unices), or set the `webdriver.chrome.driver` system property to the path of the executable.

Choosing Chrome as the target browser
-------------------------------------

Edit the `config` of your Watai test suite.

You will have to set the `browser` key (or the `browserName` key of the `driverCapabilities` hash) to `"chrome"`. If your Chrome browser is not in its default installation location (i.e. you moved it after having installed it), you will also need to give the path to its _binary_ in the `'chrome.binary'` key of the `driverCapabilities` hash.

Limitations
-----------

### WebKit ###

Relying on Chrome is not enough to check all WebKit-based browsers. You should test each browser independently. Most browsers will need their own bridging utility, just like Chrome does. See for example [SafariDriver](https://code.google.com/p/selenium/wiki/SafariDriver), and [search for others](https://code.google.com/p/selenium/w/list?can=2&q=driver&sort=pagename).

### Reliability ###

Since it goes through yet another indirection, testing with Chrome is a bit less reliable than it is with Firefox. I have regularly encountered lost keystrokes, for example.

Even though Watai does its best to clean up after itself, there may be cases where the `chromedriver` process is not killed properly. After a set of testing sessions, you should therefore make sure no runaway processes are left, with `killall chromedriver`, for example.
