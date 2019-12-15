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

The process is described in detailed on the Jekyll website. Later I found out that there's an even easier way to do the install:

    >choco install jekyll  #installs ruby, jekyll and all

However, the outcome is nearly the same (gem installs Jekyll version 4.0.0 and choco has 3.8.5 in stock).

# Content

## TypeDoc

Typedoc generates API documentation in various formats:

* An HTML website
* Markdown (with "typedoc-plugin-markdown")
* json

HTML could be used in an iframe but it would be hard to make it look like all of a piece. It doesn't integrate with Jekyll at all. Markdown doesn't work because we would have to add "Front Matter" to all files and the styling is very limited. The only good solution is to use custom templates and fill them with data from json.

In ``node_modules`` there's a module ``typedoc-default-theme`` which is a good source of inspiration.

## Github Wiki

You can extend a wiki-page url with ".md" and you get an url with the raw md data. Then you can download this with curl:

    curl https://raw.githubusercontent.com/wiki/RolandJansen/intermix.js/Getting-Started.md --output getting-started.md

Not shure how to put this together. It's late, I'm tired...

# Interesting Links

* [Next.js - static sides with react](https://nextjs.org/)
* [AMP - Advanced Mobile Pages (or sth.)](https://amp.dev/)
* [E-Commerce Tutorial](https://snipcart.com/blog/jekyll-ecommerce-tutorial)
* [Another E-Commerce Tutorial (not needed for intermix but interesting)](https://snipcart.com/blog/jekyll-ecommerce-tutorial)