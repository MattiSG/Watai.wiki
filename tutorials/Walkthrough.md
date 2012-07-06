Walkthrough: the DuckDuckGo case
================================

_This introductory walk through writing a Watai test is based on the scenario described in the [introduction](Introduction)._

Open the [`example/DuckDuckGo`](https://github.com/MattiSG/Watai/tree/master/example/DuckDuckGo) folder.

![Folder listing](duckduckgo_folderlisting.png)

We see a `config` file, two `Widget` files, a `Feature` and a `Data` file. Those are all the components of a Watai test. This walkthrough will examine them in more details.

Config.js
---------

The `config` file exports a hash with two mandatory key-value pairs:

* A `baseURL` that describes the URL at which the test should start.
* A `driverCapabilities` hash that can contain any key-value pair defined in Selenium’s [DesiredCapabilities](http://code.google.com/p/selenium/wiki/DesiredCapabilities). The most important one is `browserName`.

Widgets
-------

### DOM mapping: Elements ###

As we’ve seen earlier, DOM mapping is mandatory at some point… but it should be centralized. That’s mostly what a Widget is: the definition of a set of elements on web pages. A mapping from DOM elements, identified through selectors, to testing-environment attributes.

Open the `ZeroClickWidget` file: it is simply a hash containing another hash named `elements`. And here is our header definition, as an **element**. We will now be able to use it to retrieve the content of that header and check whether it matches the expected one.

### Semantic behaviors: Actions ###

However, Widgets are a bit more than simple mapping repositories. Indeed, interface components in webapps are not _only_ sets of elements. They can also allow offer complex actions to the user, that are triggered by combining basic actions (clicks, text input…) across their elements.

Widgets also abstract these behaviors and make them callable directly, with a meaningful name instead of repeating a series of basic actions that carry no meaning.

Open the `SearchBarWidget` file: there is once again the `elements` hash, but there’s also an **action** defined: the `searchFor` key is a Javascript function that takes a parameter and sequences different basic steps. With this action, we will be able to search for an ambiguous term, as our scenario needs.

Before writing your own actions, you will need to read a bit about [how exactly to write them](../spec/Actions).
