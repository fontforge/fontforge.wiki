```
# Change into a clean directory.

# Get the sources. (Use https if you are not using an ssh key registered with GitHub.)
git clone git@github.com:fontforge/fontforge;

# Change into the source directory and make sure that it is clean.
cd fontforge ; git clean -fdx ; git reset --hard ;

# Make the Red Hat source package and clean.
./bootstrap; ./configure; make F_METADATA_REGENERATE=1 rpm-src ; git clean -fdx ; git reset --hard ;

# Make the Ubuntu source packages (for the three versions that we presently target) and clean.
# It is necessary to use bootstrap and configure so that the Makefile exists.
# The automatic package signing may fail if you do not have the P. G. P. keys for the default packager.
# Consider using the macros F_PACKAGER_NAME and F_PACKAGER_MAIL (from pkg.mk) with the make step in order to use a different identity.
./bootstrap; ./configure; make F_METADATA_REGENERATE=1 UBUNTU_RELEASE=precise deb-src ; git clean -fdx ; git reset --hard ;
./bootstrap; ./configure; make F_METADATA_REGENERATE=1 UBUNTU_RELEASE=trusty deb-src ; git clean -fdx ; git reset --hard ;
./bootstrap; ./configure; make F_METADATA_REGENERATE=1 UBUNTU_RELEASE=utopic deb-src ; git clean -fdx ; git reset --hard ;

# Change back up to the parent directory.
cd .. ;

# Push the source packages to Launchpad.
# Launchpad may reject packages that are not signed by a registered maintainer of the target archive.
for file in fontforge*.changes ; do dput ppa:fontforge/fontforge "$file" ; done ;

```
