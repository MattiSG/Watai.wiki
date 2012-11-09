Development environment
=======================

If you want to improve Watai, this document will guide you through the necessary environment and provided helpers.

But first of all, thanks for wanting to contribute!  :)

Fork & clone
------------

Simply fork the project, and clone the repository on your machine. Go [there](https://help.github.com/articles/fork-a-repo) if you're new to GitHub and need help with this.

Build tool
----------

Build processes are automated through a bash script, `go`. All Node dev dependencies can be installed with:

	cd path/to/watai/clone
	./go dev

The following commands will then be available.

### Test ###

Test runner: [Mocha](http://visionmedia.github.com/mocha/).

	./go test

You can execute a subset of tests only if you're working on a specific part. For example, considering you're adding tests to controllers:

	./go test [--watch] controller

### Coverage ###

Test coverage analysis: Mocha + [JScoverage](https://github.com/visionmedia/node-jscoverage).

	./go coverage

### Documentation generation ###

Documentation generator: [JSdoc-toolkit](https://code.google.com/p/jsdoc-toolkit/).

Documentation syntax: [JSdoc-toolkit tags](https://code.google.com/p/jsdoc-toolkit/w/list) and [Closure Annotations](https://developers.google.com/closure/compiler/docs/js-for-compiler).

Assuming OS X and Homebrew:

	brew install jsdoc-toolkit

For other environments, download the [toolkit JAR](https://code.google.com/p/jsdoc-toolkit/downloads/detail?name=jsdoc_toolkit-2.4.0.zip&can=2&q=) and change the `JSDOC_DIR` path in the `go` script.

	./go doc [private]	# add private to include documentation of the private API

### Distribution ###

When updating examples, since this wiki uses some, new archives should be generated using `go export-examples`.

Similarly, for tagged releases, an archive with all dependencies should be exported, in order to allow for an easy install in environments with no fully functional NPM (i.e. behind corporate proxies). Such an archive is created by:

	./go dist

Unless you're an administrator of the main repository, you typically won't need this command.

Shrinkwrap
----------

If you ever update or add a module, you will need to update the [NPM shrinkwrap](https://npmjs.org/doc/shrinkwrap.html) file to lock down dependencies versions (Ruby folks, this is the same as a `Gemfile.lock`).

To do so, simply `cd` to your Watai clone and type:

	npm shrinkwrap

However, when committing, you will notice in the diff that many dependencies are added, not only the ones you added yourself. These are the developer dependencies, and **should never be committed**. Discard the hunk before committing the `npm-shrinkwrap.json` file.

Merging your changes
--------------------

Once your changes are ready, i.e. you made sure:

1. You didn't break anything (with `./go test`).
2. You tested them properly (with `./go coverage`).
3. You cleanly documented the new code (with `./go doc private`).

…you may open a [pull request](https://help.github.com/articles/using-pull-requests) to ask your new code to be merged in the baseline.

Please make sure the reason why you made these changes is clear in the pull request comments, and please reference any linked issue in these same comments.

Your pull request will then be reviewed, and eventually added to the mainline. Thanks for helping to improve Watai!  :)
