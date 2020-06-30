This is already part of npm so there is no need to use an additional task runner or custom script here. This is how it works:

    $ npm version patch    # 1.1.1 -> 1.1.2
    $ npm version minor    # 1.1.1 -> 1.2.0
    $ npm version major    # 1.1.1 -> 2.0.0

The command `npm version` increases the version number in package.json, sets a new git tag and does a git commit. Then you have to manually push the changes and publish things to the npm repo. Here is an example:

    $ npm version minor
    $ git push --follow-tags
    $ npm login --registry=https://registry.npmjs.org/   # authenticate
    $ npm publish

You can drop the `--follow-tags` flag by adding it to your config:

    $ git config --global push.followTags true

Patch versions shouldn't be published to the npm repo or get a git tag. They are used for nightly builds only. So this is what you do for a new patch version:

    $ npm version patch --git-tag-version=false
    $ git push

The default commit message is "Bumped to %s" where "%s" represents the version number. If you want to override it, do:

    $ npm version minor -m "My custom commit message"

You probably want to do this with patch versions so don't forget to omit the git tag.