The Intermix development process is based on node.js and npm so these tools should be installed. After cloning the repository you'll have to install the development dependencies:

    $ git clone https://github.com/RolandJansen/intermix.js.git
    $ cd intermix.js
    $ npm install

# Directory structure

The repository structure is straight forward:

    /demo          -> html demos
    /dist          -> compiled files for distribution
    /node_modules  -> local development dependencies (not part of the repo)
    /src           -> javascript source files
    /test          -> unit tests written for jasmine bdd

There can be additional local folders depending on which tasks you run:

    /coverage      -> unit test coverage data generated with istanbul
    /doc           -> api documentation generated with jsdoc3

and finally some configuration files:

    .eslintrc      -> linter config
    .gitignore     -> files and folders to be ignored by the scm
    .istanbul.yml  -> istanbul test coverage reporter config
    .travis.yml    -> travis integration server config
    conf.json      -> jsdoc3 config
    karma.conf.js  -> karma test runner config
    package.json   -> project configuration in npm format

# Tasks

Intermix uses the npm task runner which makes things very simple. Tasks are specified in the "scripts" section in the file package.json. The main task blocks are build, watch and test. Windows specific tasks have the postfix :cmd. Tests run on the server by default but they can also be run in chrome with karma.

    $ npm test            -> shortcut for 'npm run test', runs test and coverage on node.js
    $ npm run build       -> build files for distribution, including a minified version and sourcemaps
    $ npm run watch       -> starts watchify and an additional console with karma
    $ npm run test:karma  -> start karma test runner without watchify
    $ npm run docgen      -> generate api docs from source code comments

Not all of these tasks work on the Windows command line so there are specific tasks for that with the postfix :cmd.

    $ npm run test:cmd        -> same as 'npm test'
    $ npm run watch:cmd       -> same as 'npm run watch'
    $ npm run test:karma:cmd  -> same as 'npm run test:karma'