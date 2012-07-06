Walkthrough: the DuckDuckGo case
================================

_This introductory walk through writing a Watai test is based on the scenario described in the [introduction](Introduction)._

Open the [`example/DuckDuckGo`](https://github.com/MattiSG/Watai/tree/master/example/DuckDuckGo) folder.

![Folder listing](duckduckgo_folderlisting.png)

We see a `config` file, two `Widget` files, a `Feature` and a `Data` file. Those are all the components of a Watai test. This walkthrough will examine them in more details.

Configuration
-------------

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

Before writing your own actions, you will need to read a bit about [how exactly to write them](../spec/Actions) to avoid pitfalls.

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
