## Unit Tests

### Intermix rewrite / new architecture

While changing to typescript, redux and webcomponents the requirements for the testing framework have changed:

* test typescript and javascript code
* integrate well with the redux architecture
* integrate with different settings and environments (unit/end2end, console, is, etc)
* powerful mocking system to inject fake dependencies (like proxiquire but easier)
* easy setup, no complicated configs 

I chose jest because it meets all of these requirements. It is based on jasmine so migrating old tests shouldn't be too hard. 

#### Install

There's a npm package called ts-jest that does nearly all of the configuration. I added a "jest" section in package.json that is just a copy/paste from the ts-jest README. It's a good idea to also install jest globally to have access to console commands:

    >npm install -g jest ts-jest @types/jest

but you don't really need it. You can start the test runner by typing `npm test`.

There was a bug which caused the test-run to fail with the following message:

     SecurityError: localStorage is not available for opaque origins

The solution was to add "testURL" parameter to the jest-config in package.json:

    "testURL": "http://localhost/"

By default, testURL points to "about:blank" which causes errors when trying to access localStorage (which seems to be neede for some jsdom operations (somehow)). I don't know the exact reason for this but any valid url fixes it.
 

### legacy

intermix.js uses [jasmine v2.4](http://jasmine.github.io/2.4/introduction.html). Tests are written against a mocked web-audio-api. These mocks are provided by the [web-audio-test-api](https://github.com/mohayonao/web-audio-test-api) library. In order to get them injected into the modules under test, require statements should be mocked as well (we want the mocked AudioContext, not the real one provided by the core module).

This implies various problems because the mocked require statements should work on node _and_ in the browser with karma. Fortunately these problems are solved by a library called [proxyquire-universal](https://github.com/bendrucker/proxyquire-universal) which itself uses [proxyquire](https://github.com/thlorenz/proxyquire) and [proxyquireify](https://github.com/thlorenz/proxyquireify).

In the tests, the original proxyquire syntax can be used like this:

    require('web-audio-test-api');
    var proxyquire = require('proxyquire');
    var Sound = proxyquire('../../src/Sound.js', { 'core': global.AudioContext });

where `global.AudioContext` is the mocked api. To get this working in karma, the proxyquire-universal plugin was added to karma.conf.js:

    browserify: {
      watch: true,
      debug: true,
      plugin: ['proxyquire-universal'],
      transform: [ ['eslintify', {'continuous': true}] ]
    }

However, the drawbacks are that require calls can't be overridden globally and the require cache can't be disabled (which doesn't matter for intermix.js).
    