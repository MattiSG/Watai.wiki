Walkthrough: the DuckDuckGo case
================================

_This introductory walk through writing a Watai test is based on the scenario described in the [introduction](Introduction)._

Download the [DuckDuckGo example](https://github.com/MattiSG/Watai/wiki/tutorials/Watai-DuckDuckGo-example.zip) and open it in your file browser.

[[/tutorials/images/duckduckgo_folderlisting.png|alt=Folder listing]]

We see a `config` file, two `Widget` files, a `Feature` and a `Data` file. Those are all the components of a Watai test. This walkthrough will examine them in more details.

Configuration
-------------

The `config` file exports a hash with two mandatory key-value pairs:

* A `baseURL` that describes the URL at which the test should start.
* A `driverCapabilities` hash that can contain any key-value pair defined in Selenium’s [DesiredCapabilities](http://code.google.com/p/selenium/wiki/DesiredCapabilities). The most important one is `browserName`. If your Firefox browser is stored in an unusual location, now might be a good time to uncomment the `firefox_binary` key, too  :)

Widgets
-------

### DOM mapping: Elements ###

As we’ve seen earlier, DOM mapping is mandatory at some point… but it should be centralized. That’s mostly what a Widget is: the definition of a set of elements on web pages. A mapping from DOM elements, identified through selectors, to testing-environment attributes.

Open the `ZeroClickWidget` file: it is simply a hash containing another hash named `elements`. And here is our header definition, as an **element**. We will now be able to use it to retrieve the content of that header and check whether it matches the expected one.

### Semantic behaviors: Actions ###

However, Widgets are a bit more than simple mapping repositories. Indeed, interface components in webapps are not _only_ sets of elements. They can also allow offer complex actions to the user, that are triggered by combining basic actions (clicks, text input…) across their elements.

Widgets also abstract these behaviors and make them callable directly, with a meaningful name instead of repeating a series of basic actions that carry no meaning.

Open the `SearchBarWidget` file: there is once again the `elements` hash, but there’s also an **action** defined: the `searchFor` key is a Javascript function that takes a parameter and sequences different basic steps. With this action, we will be able to search for an ambiguous term, as our scenario needs.

Features
--------

So, we have now defined all needed elements and actions for our scenario. However, we have not yet told how those pieces fit together, nor what exactly we are going to check. This is defined in **Features**. Let’s look at the `ZeroClickFeature` file.

### Test definition: Description ###

Just like a Widget, a Feature is a hash, except that it has two expected keys instead of one.

To present what feature (expected behavior) you are testing exactly, associate a string to the `description` key. It is usually a good idea to write a sentence with “should” in it, or you can go all the way to BDD-style with a “Given-When-Then”.

### Test sequence: Scenario ###

The second expected key in a Feature is `scenario`. Its value must be an array.

The first line is simply a call to the action we defined in the `SearchBarWidget`: we are going to `searchFor` a term, `LookupTerm` (we’ll explain a bit later where it comes from, consider it defined). The only potentially tricky thing to note is that the referenced function is not to be called directly (`()`), and that parameters are listed as array elements. If you need to pass several parameters, embed them in an array (`[ arg1, arg2, … ]`).

You can defined as many **steps** in a scenario as you want, a step being, like here, an action and its parameters, or a custom function, or a state definition.

### Assertions: State definitions ###

So, with scenario steps, we know how to define sequences of actions that our widgets are to execute in a given order and with particular parameters. But we still don’t know how to actually assert something, and we’re going to need it if we want to check behavior!

Assertions in Watai are implicit. That is, you won’t have to `assert` anything (unless you want to): you’ll simply define an expected _state_, and the actual state of the current web page will be checked against it. If you know Test::Right, this is where we add a new abstraction layer.

A **state definition** is simply a hash where keys reference some Widgets’ elements, and the corresponding values are expected content of the given element.

The only tricky thing is that you cannot have an _actual_ reference as a key, only a string; so, remember to quote the keys when defining states.

Data
----

You might have wondered where the `lookupTerm` variable comes from. Open the `ZeroClickData` file: here it is!

Using **data files** to store values is optional, but it is recommended as a way to decouple concerns even more. In our example, if we wanted to test another ambiguous term, there’s absolutely no hesitation where to go define it: simply open the data file, replace `"Toto"` with the new term, start the test.

Executing the suite
-------------------

_The following assumes you have [Firefox](https://www.mozilla.org/firefox/) installed. If you don’t want to install it, read how to [[test with Chrome|Testing-with-Chrome]], for example._

Depending on whether you installed Watai globally or not through NPM, the command to issue will be slightly different:

* For a global install: `watai path/to/downloaded/Watai-DuckDuckGo-example/`.
* For a local install, within the Watai folder: `./go path/to/downloaded/Watai-DuckDuckGo-example/`.

➥ If there’s any problem (did you start the Selenium server?), don’t despair and check the [[troubleshooting guide|Troubleshooting]], there should be an easy fix  :)

To run a test suite, simply use `watai` (global install) or `path/to/go` (local install) and pass it the folder containing your config, widgets, data, and features files. Nested folders are not suppported yet.

Conclusion
----------

Ok, this was a small test suite, but it was enough to see all components of one with Watai!

Please [fork and create a pull request](https://github.com/MattiSG/Watai/) or [create an issue](https://github.com/MattiSG/Watai/issues) if you found something wrong / frustrating / poorly written in this introduction  :)

If you feel ready, you could try to create your own test suite, using the DuckDuckGo example and keeping the [PDC example](https://github.com/MattiSG/Watai/tree/master/example/PDC) nearby to see more complex uses. You could also try to [[run the example with Chrome|Testing-with-Chrome]]

[[Go back home|Home]].
