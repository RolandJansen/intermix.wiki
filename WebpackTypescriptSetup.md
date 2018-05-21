Just some notes for me to keep track of what I did and why.

Uninstall browserify and addons:
* browserify
* browserify-derequire
* eslintify
* proxyquireify
* proxyquire-universal (just needed for browserify)
* watchify
* webworkify

Install webpack and typescript via npm as dev dependencies:
* webpack
* webpack-cli (needed for >v4.0)
* typescript
* ts-loader (ts loader for webpack)
* source-map-loader (source map loader for webpack)

Added new configs. Options are straight forward (read [this](https://webpack.js.org/guides/typescript/) for details):
* tsconfig.json
* webpack.config.js

[Here](https://www.typescriptlang.org/docs/handbook/compiler-options.html) is a complete list of TypeScript compiler options.

Things that should be deleted/replaced:
* eslint (-> tslint)
* proxyquire (is there a better way to proxy imports in ts? There's [pq webpack](https://www.npmjs.com/package/proxyquire-webpack-alias) and [pq types](https://www.npmjs.com/package/@types/proxyquire))

