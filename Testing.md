## Unit Tests

intermix.js uses [jasmine v2.4](http://jasmine.github.io/2.4/introduction.html). Tests are written against a mocked web-audio-api. These mocks are provided by the [_web-audio-test-api_](https://github.com/mohayonao/web-audio-test-api) library. In order to get them injected into the modules under test, require statements should be mocked as well (we want the mocked AudioContext, not the real one provided by the core module).

This implies various problems because the mocked require statements should work on node and in the browser with karma as well. Fortunately these problems are solved by a library called [_proxyquire-universal_](https://github.com/bendrucker/proxyquire-universal) which itself uses [_proxyquire_](https://github.com/thlorenz/proxyquire) and [_proxyquireify_](https://github.com/thlorenz/proxyquireify).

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
    