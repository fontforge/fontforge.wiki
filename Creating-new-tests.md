## Overview
FontForge does not currently have tests that directly exercise the internal
code routines of FF, but rather has external tests that exercise user-level 
operations implemented by FF.  So rather than writing C code tests we write
tests using scripts.

FontForge exposes APIs to scripts written in one of two different languages.  There
is a 'native' script language unique to FF.  These scripts often have the
file extension '.pe'.  

FontForge can also run scripts in the Python language, using the APIs documented in 
["Writing python scripts to change fonts in FontForge"](http://fontforge.org/python.html)

The project README notes "... the testsuite is solely Python 3-compatible" and so you should
write new tests using Python3.  FontForge must then be built with Python3.  You will need to tell
the configure step to use Python3
```
      PYTHON=python3 ./configure 
```


## Files and Directories

Test files are placed in the ./tests/ subdirectory.  If the test uses a font
file for input data, that file is placed in ./tests/fonts/


## Running tests

### Running all tests

Currently there is only the explicit ability to run *all* of the tests at
one time.  From the build directory you use the command `make check` to
run tests.  This will run all the tests mentioned in `./tests/testsuite`

The output of "make check" will be displayed at the terminal and contains
a summary of the tests run and shows 'ok', 'skipped', or 'FAILED' result
statuses.

When individual tests fail their run listings are saved into 
`./tests/testsuite.dir/NN/` 
where `NN` is the number of the failing test. For instance, when the 
make output mentions
```
  51: Remove overlap spline count checks 2      FAILED (testsuite.at:101)
```
there will be files like
```
  -rwxrwxr-x 1  227 Jul 20 16:16 ./tests/testsuite.dir/51/run
  -rw-rw-r-- 1 1097 Jul 20 16:16 ./tests/testsuite.dir/51/testsuite.log
```
That second file has the listing from running the failing test, from both `stderr` 
and `stdout`.


### Running individual tests

To run only your test by itself you will want to use a command like:
```
   ./fontforgeexe/fontforge -script ./tests/mytest.py 
```
or if you need to tell the script where an input font file is:
```
   ./fontforgeexe/fontforge -script ./tests/mytest.py ./tests/fonts/glyphon.sfd
```
Note that this is while running in the build directory and is exercising
the executable from this build, not using the installed FontForge.

I usually add the "-quiet" option to silence FontForge's multiline 'hello' version text.


## Integrating your new test into FontForge

To add your new test to the list of tests executed by "make check" you
need to add information to two build files:
*   `Makefile.am`     which generates `Makefile.in`  and thence  `Makefile`
*   `testsuite.at`    which generates `testsuite`

### Makefile.am

You must modify `Makefile.am` to tell it about the new files you are adding.

If you have a new font file used by your test you must put it into the
`./tests/fonts/` subdirectory.  Then add the font's filename to the `EXTRA_DIST` 
list in `Makefile.am` having the comment `# test fonts`

Your new test script file must be put into the `./tests/` subdirectory.
Then add that filename to the `EXTRA_DIST` list in `Makefile.am` having
the comment `# native test scripts` (if a FF native script source file (.pe))
or the comment `# python test scripts` (if a Python script source file (.py))

An example diff of the changes to `Makefile.am` is:
```
--- a/tests/Makefile.am
+++ b/tests/Makefile.am
@@ -78,6 +78,7 @@ EXTRA_DIST += fonts/AddExtremaTest2.sfd fonts/AddExtremumTest.
        fonts/Hinting.sfd fonts/ItalicHand.sfd                          \
        fonts/NimbusLGCUni-Regular.sfd fonts/NumberPoints.sfd           \
        fonts/OmittedCharBugs.sfd fonts/OverlapBugs.sfd                 \
+        fonts/OverlapCounts1.sfd                                \
        fonts/QuadOverlapBugs.sfd fonts/QuadraticConversionBug.sfd      \
        fonts/SimplifyBugs.sfd fonts/SplineOverlapBug1.sfd              \
        fonts/StrokeTests.sfd fonts/VKern.sfd README
@@ -127,7 +128,7 @@ EXTRA_DIST += helper107.pe helper118A.pe helper118B.pe
 EXTRA_DIST += findoverlapbugs.py test0001.py test0101.py       \
        test1001.py test1001a.py test1001b.py test1001c.py      \
        test1002.py test1003.py test1004.py test1005.py         \
-       test1006.py test1007.py
+       test1006.py test1007.py test1008a.py test1008b.py
```

### testsuite.at

You must modify `testsuite.at` to tell it how to run the new test you are adding.

If you are adding a native script test file, you will add a description line like
```
    check_pedit([Replace with reference],[test115.pe],[n019003l.pfb])
```
and placed at the end of the section labelled "FontForge Native Scripting Tests".

The first argument is the unique short title of the test.  Second is the filename
of the new test script.  If your script uses a font file, mention that in
the third argument, or if no font is used just omit the third argument.

If you are adding a Python script test file, the added description line looks like
```
  check_python([Remove overlap spline count checks 2],[test1008b.py],[OverlapBugs.sfd])
```
and placed at the end of the section labelled "FontForge Python Scripting Tests".
The format is the same as above.

An example diff of the changes to `testsuite.at` is:
```
--- a/tests/testsuite.at
+++ b/tests/testsuite.at
@@ -97,6 +97,8 @@ check_python([Clockwise direction test],[test1004.py],[Directi
 check_python([Generate duplicate fonts test],[test1005.py],[AddExtremaTest2.sfd
 check_python([Math table test],[test1006.py])
 check_python([Check for splinestroke 0 len fail],[test1007.py],[ayn+meem.init.s
+check_python([Remove overlap spline count checks 1],[test1008a.py],[OverlapCounts1.sfd])
+check_python([Remove overlap spline count checks 2],[test1008b.py],[OverlapBugs.sfd])
 #check_python([find overlap bug],[findoverlapbugs.py])

 #--------------------------------------------------------------------------
```

### Checking build file changes

You can test that your changes to build files generate the correct output commands by
running `make testsuite` from the `./tests/` subdirectory.

  
When you have finished readying your changes for a commit you should 
see that you've touched these files (with your filenames):
```
    > git status
    On branch test_found_problem
    Changes to be committed:

            modified:   tests/Makefile.am
            modified:   tests/testsuite.at
            new file:   tests/mytest.py
            new file:   tests/fonts/glyphon.sfd
```

## Asides

At least once I've seen Python tests throw an error:
```
   NameError: name 'sys' is not defined
```
This from one test file even though there were *two* tests that didn't 
import `sys`.  The fix was the obvious one of adding the explicit import:
```
   import sys, fontforge
```

The APIs exposed to Python scripts are implemented in `fontforge/python.c`, 
which you might want to consult when the documentation confuses.