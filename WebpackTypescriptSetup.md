Just some notes for me to keep track of what I did and why.

## Basic Install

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

Added `declaration` flag to `tsconfig.json` so the compiler will generate typedefs.

[Here](https://www.typescriptlang.org/docs/handbook/compiler-options.html) is a complete list of TypeScript compiler options.

Webpack ist very comprehensive. Here's a link to the [official guides](https://webpack.js.org/guides).

## eslint -> tslint

    >npm uninstall --save-dev eslint
    >npm install tslint tslint-loader --save-dev
    >node .\node_modules\tslint\bin\tslint --init  #adds tslint.json

See `webpack.config.js` for the config. Tslint has a [website](https://palantir.github.io/tslint/) and a [npm page](https://www.npmjs.com/package/tslint-loader) which are good starting points. Finally, `.eslintrc` was deleted.

Now linting is enabled in `npm run build` and `npm run lint`. If you want to use the cli you should install it globally:

    >npm install -g tslint

### Things that should be deleted/replaced

* proxyquire (is there a better way to proxy imports in ts? There's [pq webpack](https://www.npmjs.com/package/proxyquire-webpack-alias) and [pq types](https://www.npmjs.com/package/@types/proxyquire))

### Imported types for js APIs

    >npm install --save-dev @type/webaudioapi

### Merging output type definition files
tsc generates with the "declarartion" flag type files for every input file but we want one single lib- and type-file. This can be archived with dts-bundle (npm). There's also a webpack wrapper:

    npm install --save-dev dts-bundle
    npm install --save-dev dts-bundle-webpack-wrapper

The [npm page](https://www.npmjs.com/package/dts-bundle-webpack-wrapper) is a good source of information. I added `"declarationDir"` to `tsconfig.json`. In `webpack.config.js` I added an ignore-rule for *.d.ts files (optional, should not be needed) and a plugin-section for the wrapper.


