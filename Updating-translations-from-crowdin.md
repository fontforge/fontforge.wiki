* Go to https://crowdin.com/project/fontforge/translations and click 'Build and download'. You will need to have manager permissions to do this.
* Ensure you have a checkout of FontForge that is in sync **with latest master**
* Generate the POT file first:

  ```bash
  cd build
  ninja potfiles
  ```

* Then run the update helper:

  ```
  ../po/tools/apply_crowdin_updates.sh "/path/to/FontForge (translations).zip"
  ```
  What this does:

  * Extracts translation PO files from the zip.
  * Applies `../po/tools/update.py` for each locale.
  * Cleans temporary extracted updates afterward.

* _[Optional]_ explicit POT path:

  ```
  ../po/tools/apply_crowdin_updates.sh "/path/to/FontForge (translations).zip" ./po/FontForge.pot
  ```
* Finally, review changes, stage, and commit.