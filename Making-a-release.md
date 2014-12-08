Checkout the sources that you would like to tag as a release.

Add a tag for the name of the release. (FontForge's versioning conventions are a bit unconventional right now.) Then push to the main repository.

```
git tag -a 20141126; git push --tags origin;
```

Then go to the [tags page for FontForge on GitHub] (https://github.com/fontforge/fontforge/tags) and add release notes for the selected tag.

After making the release, it may be a good idea to create source packages and to trigger Launchpad builds of the new release. See [Package Publishing] (https://github.com/fontforge/fontforge/wiki/Package-Publishing).
