Libraries
=========

WebDriver
---------

The chosen implementation for WebDriver is [wd](https://github.com/admc/wd#readme), since the [official WebDriverJS](https://code.google.com/p/selenium/wiki/WebDriverJs) by the Selenium team does too much. Indeed, it abstracts away its asynchronous core by [managing an actions stack](https://code.google.com/p/selenium/wiki/WebDriverJs#Managing_an_Asynchronous_API), but that is actually limiting when trying to do [spin asserts](http://sauceio.com/index.php/2011/04/how-to-lose-races-and-win-at-selenium/).

It also throws global exceptions when elements are missing, within callbacks, which makes it impossible to catch. This is supposed to be handled through [promises](http://wiki.commonjs.org/wiki/Promises/A), but their implementation is not consistent in its reject vs. throw choice, as the following code shows:

	var webdriver = require('selenium-webdriverjs'),
		promises = require('q');

	var driver = new webdriver.Builder()
							.usingServer('http://127.0.0.1:4444/wd/hub')
							.withCapabilities({
								browserName: 'chrome'
							}).build();

	function resolve() {
		console.log('resolved', arguments);
	}

	function reject() {
		console.log('rejected', arguments);
	}

	var deferred = promises.defer();

	driver.get('http://www.google.com');
	driver.findElement(webdriver.By.id('nonexistant')).then(
		deferred.resolve,
		deferred.reject
	);

	deferred.promise.then(
		resolve,
		reject
	);

This code will reject the promise by calling the `deferred.reject` callback (expected behaviour), but it will _also_ throw an exception. Replacing the `deferred.resolve` and `deferred.reject` callbacks by their simpler counterparts `resolve` / `reject` prevents throwing.
