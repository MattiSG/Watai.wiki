Why you should use Watai
========================

Intended users
--------------

Watai is aimed at websites and web applications that are complex enough to benefit from a little higher investment up front for the safety of a complete regression detection suite.

Since the same tests can be run in almost any browser*, any webapp can also easily check cross-browser functional support.

_* supported by WebDriver, i.e. practically [all browsers](http://seleniumhq.org/about/platforms.html)_

Strengths
---------

- Enforcement of a high quality architecture for maintainable tests.
- Simple cascading configuration makes test sharing across environments very easy.
- High quality developer documentation (user documentation to come when things are more stabilized). That means you could _actually_ fix things or add functionality and do not have to depend on the original developer.
- 100% test coverage on most code (only file loading not covered yet). You can check this with `go coverage`.
- Out-of-the-box async (AJAX…) support, as well as much more resilience than WebDriver, whose failures are wrapped.
- Helpful error messages (save for the ones that come from WebDriver, they are not wrapped yet).

Limitations
-----------

Watai, like any **integration-level** testing framework, can not be considered a properly testing strategy on its own.

You should have unit tests for your application, usually written in the language of the corresponding part (i.e. Javascript tests for client-side code, another set in the language of the server…). If your application is complex, adding functional-level tests is a good thing.

Integration-level testing validates _scenarios_, expected behavior, but cannot help in pinpointing a failure origin as much as unit testing can. Moreover, even though Watai does its best to seriously improve the process of writing and maintaining such high-level tests, since they run across so many components, they will always require more effort.

Watai has the same limitations as any other integration-level testing tool: it has to be used at the proper stage, and to validate reasonably complex behavior to add value.
