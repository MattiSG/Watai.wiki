Tutorial: the DuckDuckGo example
================================

Subject
-------

We’ll present a test for the [DuckDuckGo](https://duckduckgo.com) search engine. This engine has a nice disambiguation feature: the “Zero Click Info” box.

> DuckDuckGo is just like Google, except that it doesn’t [track you](http://dontbubble.us/) and your searches.

Let’s imagine we are engineers at DuckDuckGo, and we want to test whether a Zero Click Info box comes up for an ambiguous request: **“Toto”**.

[[/tutorials/images/duckduckgo_search.png|align=center]]

Are we looking for the band? The footballer? The African textile vendor? The result page should help the user narrow down his search.

[[/tutorials/images/duckduckgo_zeroclickbox.png|align=center]]

> The “Zero Click Info” box for an ambiguous request is labeled “Meanings of <request>”.


Scenario
--------

Based on the above requirements, we can formalize the following testing scenario:

1. Go to `duckduckgo.com`.
2. Type “Toto” in the search field.
3. Submit the research form.
4. Ensure that a box with the “Meanings of Toto” header is presented to the user.


Files
-----

Download the [DuckDuckGo example](https://github.com/MattiSG/Watai/wiki/tutorials/Watai-DuckDuckGo-example.zip) and open it in your file browser.

[[/tutorials/images/duckduckgo_folderlisting.png|alt=Folder listing]]

We see a `config` file, two `Widget` files, a `Feature` and a `Data` file. Those are all the components of a Watai test. This walkthrough will examine them in more details.


Configuration
-------------

The `config` file exports a hash with two mandatory key-value pairs:

* `baseURL`, that describes the URL at which the test should start.
* `browser`, that defines which browser should be used to run the test.

> It also contains an optional `driverCapabilities` hash, which can be used to request for advanced conditions.
> If your Firefox browser is stored in an unusual location, specify its path now in the `firefox_binary` key of the `driverCapabilities` hash.


Widgets
-------

### DOM mapping: Elements ###

DOM mapping is mandatory for your tests to have knowledge of the structure of the tested web page. That’s exactly what a **Widget** provides: a mapping from DOM elements, identified through selectors, to testing-environment attributes.

Open the `ZeroClickWidget` file: it is simply a hash entry. And here is our header definition, as an **element**. It maps a meaningful testable name to a CSS selector describing how this element is retrievable in the DOM.
We will now be able to use it to retrieve the content of that header.


### Semantic behaviors: Actions ###

However, a **Widget** is a bit more than simple DOM maps. Indeed, interface components in webapps are not _only_ sets of elements. They can also offer complex actions to the user, triggered by basic actions such as clicks or keystrokes on their elements.

A **Widget** also abstracts these behaviors and make them callable directly, with a meaningful name instead of repeating a series of basic actions that carry no meaning.

Open the `SearchBarWidget` file: there are once again **elements**, but there’s also an **action** defined: the `searchFor` key is a JavaScript function that takes a parameter and sequences two basic steps: typing a string in a field, and clicking a submit button.
With this **action**, we will be able to search for an ambiguous term, as our scenario needs.

> The `then` syntax is here because all action steps are sequenced as [promises](http://wiki.commonjs.org/wiki/Promises/A), an abstraction over asynchronous operations.
> Don't worry, you don't need to understand this in details at this point. You may come back to this if you need to write complex actions.


### Naming ###

A widget file contains one **widget**, and has to end in `Widget.js`.


Features
--------

So, we have now defined all needed **elements** and **actions** for our scenario. However, we have not yet defined how these pieces fit together, nor what we are going to check
This is what a **Feature** is for. Let’s look at the `1 - ZeroClickFeature` file.


### Test definition: Description ###

Just like a **Widget**, a **Feature** is series of hash entries, except that it has two mandatory keys.

To present what expected behavior you are testing exactly, you will have to associate a string to the `description` key.

> It is good practice to write a sentence with “should” as the main verb, so that failures and successes may both be meaningful.


### Test sequence: Scenario ###

The second expected key in a Feature is `scenario`. Its value must be an array.

The first line is simply a call to the **action** we defined in the `SearchBarWidget`: we are going to `searchFor` a term, `lookupTerm` (we’ll explain a bit later where it comes from, consider it defined).

You can define as many **steps** in a **scenario** as you want. A **step** can be, like here, an **action**, a custom function, or a state definition. All these steps will be executed in order, always waiting for the previous one to have finished.


### Assertions: State definitions ###

So, with **scenario steps**, we know how to define what our widgets are to execute. But we still don’t know how to actually check behavior!

Assertions in Watai are implicit. That is, you won’t have to `assert` anything (unless you want to): you’ll simply define an expected **state**, and the actual state of the current web page will be checked against it.

A **state definition** is simply a hash where keys reference some **elements**, and the corresponding values are matched against the given elements.

The only tricky thing is that you cannot have an _actual_ reference as a key, only its name. So, _remember to quote the keys when defining states_.

> In the end, all files manipulated by Watai are JavaScript (possibly wrapped by automatically-added curly braces). The syntax is thus JavaScript, and that's why hash keys containing dots must be protected by quotes.


### Naming ###

A feature file contains one **feature**, and has to end in `Feature.js`.

You may also have noticed the `1 - ` prefix of the **feature** filename. Such indices are needed for Watai to determine dependencies. Currently, there is no support for complex dependencies, so your test suite has to be linear. To make that explicit, **feature** filenames have to be prefixed with their index.

> Indices don't have to be continuous, i.e. you may have features 1, 2, 3 and 5 without any harm.
> This also means you can quickly exclude a feature from being evaluated by renaming it to something like `x4 - MyFourthFeature.js`.


Data
----

You may have wondered where the `lookupTerm` variable came from. Open the `ZeroClickData` file: here it is!

Using **data files** to store values is optional, but it is recommended as a way to decouple concerns even more. In our example, if we wanted to test another ambiguous term, there’s no hesitation where to define it: simply open the data file, replace `"Toto"` with the new term, and restart the test.

> You may have as many data files as you like, and name them as you please. As long as they end with `Data.js`, they will be loaded and their variables will be made available in the suite.


Executing the suite
-------------------

To run a test suite, simply use `watai` and pass it the path to the folder that contains your config, widgets, features and data files.

_The following assumes you have Firefox installed. If not, [do it now](https://www.mozilla.org/firefox/). If you don’t want to install Firefox, read how to [[test with Chrome|Testing-with-Chrome]], for example._

	watai path/to/downloaded/Watai-DuckDuckGo-example/

➥ If there’s any problem (did you start the Selenium server?), don’t despair and check the [[troubleshooting guide|Troubleshooting]], there should be an easy fix  :)


Conclusion
----------

Ok, this was a small test suite, but it was enough to see all parts of Watai, congratulations!

### Where to go next? ###

- You could try to create your own test suite, using the DuckDuckGo example and keeping the **[PDC example](https://github.com/MattiSG/Watai/tree/master/example/PDC)** ([download it](https://github.com/MattiSG/Watai/wiki/tutorials/Watai-DuckDuckGo-example.zip)) nearby to see more complex uses.
- You could also try to **[[run the example with Chrome|Testing-with-Chrome]]**.
- If you’re still not sure about Watai or where it should fit in your development process, check out the [[rationale|Rationale]].

- - - - - - -

> If something in this introduction could be improved, please do so! This is a wiki, and all new users will thank you  :)
> If you think of bigger modifications, please [create an issue](https://github.com/MattiSG/Watai/issues) so we can discuss it.
