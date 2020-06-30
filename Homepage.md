The branch on which the homepage is maintained is _homepage_. Docusaurus V2 is used as framework.

Start the watcher:

`npm run start`


This page is a collection of notes about the homepage setup.

I use [Jekill](https://jekyllrb.com) to generate the intermix homepage from different information sources such as the readme/changelog/license files, html pages from tsdoc and wiki pages from this repo.

# Installation

I did this on a Windows10 machine so [Ruby](https://www.ruby-lang.org/en/) has to be installed first. There are several ways to do this, e.g. with the installer wizard, in a cygwin bash or with a package manager.

## Ruby Install

I use the [Chocolatey](https://chocolatey.org/) package manager, so I just did (on an admin console)

    >choco install ruby
    >choco install ruby2.devkit

After the installation I ran ``ridk`` which is needed to install gems with native extensions. Without the package manager this would have probably been done by the installer wizard. It installs [MinGW](http://www.mingw.org/) and some other tools.

    >ridk install

## Jekyll Install

Again on an admin console

    >gem install jekyll bundler
    >jekyll -v  #should output "jekyll <version>"

The process is described in detailed on the Jekyll website. Later I found out that there's an even easier way to do this:

    >choco install jekyll  #installs ruby, jekyll and all

However, the outcome is nearly the same (gem installs Jekyll version 4.0.0 and choco has 3.8.5 in stock).

# Content

## TypeDoc

Typedoc generates API documentation in various formats:

* HTML
* Markdown (with "typedoc-plugin-markdown")
* json

HTML could be used in an iframe but it would be hard to make it look like all of a piece. It doesn't integrate with Jekyll at all. Markdown doesn't work because we would have to add "Front Matter" to all files and the styling is very limited. The only good solution is to use custom templates and fill them with data from json.

In ``node_modules`` there's a module ``typedoc-default-theme`` which is a good source of inspiration.

The json file is generated in the `data` folder of the master branch. To get the api data into the homepage branch we use `git subtree`. First we have to add the subtree to the branch [as described here](https://gist.github.com/cobyism/4730490):

   >git checkout master  # just in case we are not on the master branch
   >git subtree split --prefix data -b homepage  # create a local gh-pages branch containing the splitted output folder
    >git push -f origin homepage:homepage  # force the push of the gh-pages branch to the remote gh-pages branch at origin
    >git branch -D gh-pages  # delete the local homepage branch

## Github Wiki

You can extend a wiki-page url with ".md" and you get an url with the raw md data. Then you can download this with curl:

    curl https://raw.githubusercontent.com/wiki/RolandJansen/intermix.js/Getting-Started.md --output getting-started.md

Not shure how to put this together. It's late, I'm tired...

# Deploying the "out" folder to Github Pages

The [general approach](https://github.com/zeit/next.js/wiki/Deploying-a-Next.js-app-into-GitHub-Pages) is to simply add a `.nojekyll` file and keep track of the link urls. As [described here](https://gist.github.com/cobyism/4730490) you can use a subfolder of a branch as a source for Github pages with the help of `git subtree`.

## Known Problems

I experienced the following error:
```
 ! [rejected]        401b90b9f9a03223540a5425fb64880039a04c07 -> gh-pages (non-fast-forward)
error: failed to push some refs to 'https://RolandJansen@github.com/RolandJansen/intermix.js.git'
hint: Updates were rejected because a pushed branch tip is behind its remote
hint: counterpart. Check out this branch and integrate the remote changes
hint: (e.g. 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

I'm not shure but I think the reason is, but I found [this answer](https://stackoverflow.com/questions/13756055/git-subtree-subtree-up-to-date-but-cant-push) that worked for me:

First I did a subtree split which gave me a hash:

```
λ git subtree split --prefix out gh-pages
19296259abe7431679d19fc26a371ed8cd5fc730
```

Then I used that hash in the push command:

```
λ git push origin 19296259abe7431679d19fc26a371ed8cd5fc730:gh-pages --force
```


# Interesting Links

* [Next.js - static sides with react](https://nextjs.org/)
* [AMP - Advanced Mobile Pages (or sth.)](https://amp.dev/)
* [E-Commerce Tutorial](https://snipcart.com/blog/jekyll-ecommerce-tutorial)
* [Another E-Commerce Tutorial (not needed for intermix but interesting)](https://snipcart.com/blog/jekyll-ecommerce-tutorial)