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

Be sure to check the pre-release checkbox, so that binaries for Windows and Mac, and a self-contained tarball for build systems without net access, can be successfully built and uploaded to the release. Then the status can be changed to a full release. 

## Post-release

After making the release:

* create source packages and trigger Launchpad builds of the new release (See [Package Publishing](https://github.com/fontforge/fontforge/wiki/Package-Publishing))

* Update https://github.com/Homebrew/homebrew/blob/master/Library/Formula/fontforge.rb

* Update https://en.wikipedia.org/wiki/FontForge