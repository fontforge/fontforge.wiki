FontForge's versioning conventions are a bit unconventional right now, following a `YYYYMMDD` format. 

Checkout the sources that you would like to tag as a release
add a tag for the name of the release
push to the main repository

```sh
$ git checkout a7e7ae987;
$ git tag -a 20150210; 
$ git push --tags origin;
```

Then go to the tags page for FontForge on GitHub, https://github.com/fontforge/fontforge/tags, and add a release note for the new tag.

> This release fixes X, Y, Z and adds A, B C.
> 
> * [Windows package](http://fontforge.github.io/en-US/downloads/windows/)
> * [Mac package](http://fontforge.github.io/en-US/downloads/mac/)
> * Mac Homebrew can also install this release
> * Ubuntu and Debian packages are available from https://launchpad.net/~fontforge/+archive/ubuntu/fontforge
> * Source package `fontforge-20150228.tar.gz` and `fontforge-20150228.spec` file below are designed to include all dependencies not available from the standard repositories of the target system since some build platforms block Internet access (but allow local access to package repositories). If the GitHub tarball (or sources from git) compile properly in your target build system, there is no compelling reason to use this release tarball. gnulib is enormous and is available in standard repositories, but included here because the versions available from most package repositories omit certain features that FontForge uses.

Be sure to check the pre-release checkbox, so that these packages can be successfully built and uploaded to the release:

- [ ] Windows installer
- [ ] Mac app
- [ ] self-contained tarball for build systems without net access, and spec file

Then the status can be changed to a full release. 

## Post-release

After making the release:

* create source packages and trigger Launchpad builds of the new release (See [Package Publishing](https://github.com/fontforge/fontforge/wiki/Package-Publishing))

* Update https://github.com/Homebrew/homebrew/blob/master/Library/Formula/fontforge.rb and https://github.com/fontforge/fontforge/blob/master/travis-scripts/fontforge.rb

* update the windows downloads page

* update the mac downloads page

* Update https://en.wikipedia.org/wiki/FontForge

* Post an announcement on the fontforge-users and fontforge-developers mailing list