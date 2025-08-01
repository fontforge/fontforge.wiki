It's partially scripted at the moment, and it should be possible to create a more comprehensive script in the future.

* Go to https://crowdin.com/project/fontforge/translations and click 'Build and download'. You will need to have manager permissions to do this.
* Extract the po files somewhere.
* Ensure you have a checkout of FontForge that is in sync **with latest master**

```bash
cd build
ninja potfiles
cd ../po

# You should have dumped the updated po files under updates/ for this script to work
python ./update.py ../build/po/FontForge.pot
```
Once done, stage and commit.