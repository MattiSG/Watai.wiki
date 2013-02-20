Experimental
============

A list of experimental / developer-level features, setups and anything.

**WARNING: support for anything documented here is not guaranteed at all!**

Configuration keys
------------------

#### matchTriesDelay ####

The delay, in milliseconds, between each retry in case of feature steps failures that happen before the end of the timeout.

#### `log` ####

Defines the logging levels and transports.

Each key contains the associated [Winston](https://github.com/flatiron/winston#README) setup hash.

The available categories are:

- `init`: information about Watai initialization; useful only if you want to debug Watai itself.
- `load`: information about loading and parsing of suite files.
