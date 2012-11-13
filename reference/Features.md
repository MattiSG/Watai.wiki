Features reference
==================

A Feature is a hash containing two keys: `description` and `scenario`.

File naming
-----------

Feature files have to start with a numerical (positive integer) index, and end with `Feature.js`.

Prefix indices are needed for Watai to determine dependencies. Currently, there is no support for complex dependencies, so your test suite has to be a linear scenario. To make that scenario explicit, feature filenames have to be prefixed with their index.

Indices don't have to be continuous, i.e. you may have features 1, 2, 3 and 5 without any harm.

### Best practice ###

Separate the names of your features from their prefixes with a dash, such as `1 - MyFirstFeature.js`, `2 - MySecondFeature.js`… prefix of the feature filename.

You can quickly exclude a feature from being evaluated by renaming it to something like `x4 - MyFourthFeature.js`, without anything else.

Description
-----------

The description of a feature is a String. It is a human-readable description of the expected behavior the scenario is testing.

Scenario
--------

A feature scenario is an array of **steps**, stored in the `scenario` key of the feature hash. You can define as many steps in a scenario as you want.

### Action step ###

Any Widget action (functions defined in widgets) may be referenced as a step.

These functions **must not be called**, they have to simply be referenced.

Parameters to an action step are simply listed in the scenario array, after the method they are to be passed to.

Example:

- in `MyWidget.js`:

	{
		elements: { myField: { id: 'field' } },
		write: function write(text) {
			return this.field = text;
		}
	}

- in `1 - MyFeature.js`:

	{
		description: 'Writes something to a field',
		scenario: [
			MyWidget.write,	// the action is only referenced, not called
			'something'		// the parameter that will be passed to the `write` action when it is called
		]
	}

If you need to pass several parameters, simply list them one after the other (`scenario: [ action, arg1, arg2, … ]`).

### State description step ###

A **state description** is an object listing widget elements and their corresponding expected value.

Any hash in a scenario will be interpreted as a state description. Each key/value pair is called a **state descriptor**.

#### Keys ####

State descriptors have **element selectors** as keys. That is, a String that selects an element inside an existing widget.

Example:

- in `MyWidget.js`:

	{
		elements: { myField: { id: 'field' } }
	}

- corresponding state descriptor key: `'MyWidget.myField'`.

Remember that keys have to be strings and, as they contain dots, will need to be quoted for the JavaScript parser to allow them.

#### Values ####

Values of state descriptors may be one of the following:

- A String against which the textual content (or the `value` attribute for inputs) will be matched (exact match).
- A RegExp against which the textual content (or the `value` attribute for inputs) will be matched.
- A Boolean defining mandatory presence (`true`) or mandatory absence (`false`) from the user-visible DOM.

#### Options ####

State descriptions may define some options.

The `timeout` key of a state description determines how long to wait at most until a content match.

If the content of an element changes to a value other than the expected one (before the end of the timeout), this will fail immediately.

### Custom function ###

You may also reference any custom function, either defined inline or referenced from a Data file, as a scenario step.

Calling and arguments passing constraints are the same as for action steps (see above).
