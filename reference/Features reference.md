Features reference
==================

Naming
------

Feature files have to start with a numerical (positive integer) index, and end with `Feature.js`.

State descriptions
------------------

### `timeout` ###

The `timeout` key of a state description determines how long to wait at most until a content match.

If the content of an element changes to a value other than the expected one (before the end of the timeout), this will fail immediately.
