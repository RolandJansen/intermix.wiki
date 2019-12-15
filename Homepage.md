This page is a collection of notes about the homepage setup.

I use [Jekill](https://jekyllrb.com) to generate the intermix homepage from different information sources such as the readme/changelog/license files, html pages from tsdoc and wiki pages from this repo.

# Installation

I did this on a Windows10 machine so ruby must be installed first. There are several way to do the installation, e.g. with the installer wizard, in a cygwin bash or (what I did) with a package manager. The whole process is described in detailed on the Jekyll website.

## Ruby Install

Jekyll is written in [Ruby](https://www.ruby-lang.org/en/) so we have to install it first. I use [Chocolatey](https://chocolatey.org/) as package manager, so I just did (on an admin console)

    >choco install ruby
    >choco install ruby2.devkit

After the installation I run ``ridk`` which is needed to install gems with native extensions. Without the package manager this would probably have been done by the installer wizard. This installs [MinGW](http://www.mingw.org/) and some other tools.

    >ridk install

## Jekyll Install

This is an one-liner on an admin console.

    >gem install jekyll bundler
    >jekyll -v  #should output "jekyll <version>"

Later I found out that there's an even more easy way to do the install:

    >choco install jekyll

However, the outcome is the same.

