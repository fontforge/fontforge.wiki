It's a bit manual at the moment, although it should be possible to script at least to some degree in the future.

* Go to https://crowdin.com/project/fontforge/settings#translations and click 'Build and download'. You will need to be signed in to do this.
* Extract the po files somewhere.
* Ensure you have a checkout of FontForge that is in sync **with latest master**

```bash
cd build
ninja potfiles
cd ../po
# Suppose you've dumped the updated po files under updates/
msgmerge --no-location -N -F updates/hr.po ../build/po/FontForge.pot -o hr_new.po
# Repeat above for the rest of the updated files
```

Then in a text editor copy the headers across from the old po file to the new po file. Update attributions as necessary (i.e. who wrote the translations).

Once done, move the new files over the old, i.e. `mv hr_new.po hr.po` and commit.