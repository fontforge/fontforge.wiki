### Note: This page is far out of date now

Try following the [CMake instructions](https://github.com/fontforge/fontforge/wiki/CMake-guide-for-FontForge) as a starting point.  

### Introduction
Here we assume you are starting out with a completely new Cygwin installation, and then want to build FontForge within that new Cygwin environment.  You will need to follow all the steps below.

If you already have Cygwin installed, your installation might still be missing some of the packages needed in order to build FontForge.  Check the steps below and see which tools, utilities and other packages you might not have installed yet.

We are also assuming you have the [native Git client](http://git-scm.com/download/win) installed.  The `git` program from the Cygwin package can be used, once you have that installed.  But that package has some mysterious dependencies which can cause it to not work sometimes.  Using the Windows native git client from Cygwin is perhaps a better idea.

### Overview
The Cygwin setup utility will initialize your `C:\cygwin` directory with the default installed Cygwin packages that everyone needs.  Since you are not an average user (being ambitious and building packages from source) you will need to install additional packages before building FontForge.

For one example, the 'make' package is not installed by default.  We need that build utility as well as others, and then a number of library packages also.

FontForge documents its library dependencies in a couple different places, such as 
* [.travis.yml](https://github.com/fontforge/fontforge/blob/master/.travis.yml)
* [INSTALL-git.md](https://github.com/fontforge/fontforge/blob/master/INSTALL-git.md)
* [debian/control](https://github.com/fontforge/fontforge/blob/master/debian/control)

along with mentioning a couple of the utility packages that are needed.

However, those lists and descriptions don't address the gaps between the default Cygwin install and what you need to build FontForge - utilities, libraries, and extra bits.  The FontForge build assumes you have a reasonable development platform.  Here's how to get that....

### Install the build utilities and tools
Building FontForge requires a number of utilities and tools.  These include
* autoconf
* automake
* gettext
* libtool
* m4
* make
* patch
* pkg-config

You must re-run the Cygwin setup program and select these packages for installation.  AS of today (July 2014) these 10 packages are:
*    autoconf2.5 2.69-2
*    autoconf 13-1
*    automake 1.14 1.14.1-1
*    automake 9-1
*    gettext-devel-0.18.3.2-2 
*    patch-2.7.1-1
*    libtool-2.4.2-5
*    m4-1.4.17-1 
*    make-4.0-2   
*    pkg-config-0.28-1 

You shouldn't have to worry about the exact versions, rather, just select the latest version from the list of packages.

Some of these packages are **pigs**, pulling in a large number of other packages as dependencies.  m4 alone pulls in 4 or 5 languages: `perl`, `python2`, `ruby`, `tcl` and I think `lua`, plus a full `Tex` implementation, plus bits of X11 and more!  This setup run will take a 'little' time.

### Installing the library dependencies
Once the above packages have installed quite a number of FontForge's library dependencies will have already been installed also.  You will only need to add the ones missed so far.  Re-run the Cygwin setup program and select:
*    libcairo-devel
*    libglib2.0-devel
*    libpango1.0-devel
*    libxml2-devel

### FontForge and Python3

If you want to use Python scripting you will need to decide which major version of Python to use.  Python2 has already been pulled in by the previous Cygwin setup installs above.  And since Python2 is the default version that FontForge assumes, you don't need to do anything more but just build FontForge.

But if you want to use Python3 for your FontForge scripting you will need to install that version.  Re-run the Cygwin setup program and select:
*    python3-3.2.3-1 

When you build FontForge you will need to tell it to use Python3 with
>    PYTHON=python3 ./configure

### Ready, set, build!

You should now have all the parts ready for the FontForge build.  I'll assume you want to grab the latest copy from Github.  After opening a Cygwin terminal window, move to where you want to put the FontForge source and do
```
    git clone git@github.com:fontforge/fontforge.git fontforge
    cd fontforge
    ./bootstrap   >do_bootstrap.01 2>&1
    ./configure --prefix="$HOME/local" >do_conf.01 2>&1
    make          >do_make.01     2>&1
    make install  >do_install.01  2>&1
```
I always capture the build listings as is shown above because things *sometimes* break, and it's nice to have something to examine for clues or quote to maillists.  Check the results from each step before starting the next.


### Asides

Cygwin does not have a package for `libspiro`.  If you want that feature, you will have to [grab that source](https://github.com/fontforge/libspiro) separately and build it for inclusion within FontForge.  I haven't done that yet under Cygwin...

If you have built FontForge on other systems, you will notice the longer time it takes building under Cygwin.  That's a 'feature' of Cygwin.  It's good, but slow.