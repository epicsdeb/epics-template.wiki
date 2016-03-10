# Templates for Debian packaging of an EPICS support module

This repository (excluding this README.md) constitutes a template for packaging an EPICS support module for Debian Linux.

Two variations are provided depending on how the packaging files are tracked.

## Native package

When the packaging files ('debian/' sub-directory) is tracked along with the module source.
In this case there is no distinction between the version of the module and version of the package.
This is suitable when the module author has also done the packaging.

This is denoted by a version number without a dash '-'.

## Non-native package

When the packaging file are tracked separately from the module source, typically be a different person(s).
In this case the module (or upstream) version number gets dash '-' and a suffix each time the packaging
is updated.
For example, upstream version 1.1 is packaged as 1.1-1, then with some changes as 1.1-2.

For a non-native package, use of the
[git-buildpackage](http://honk.sigxcpu.org/projects/git-buildpackage/manual-html/gbp.html)
utility is recommended.

The non-native template is found on the
[master branch](https://github.com/epicsdeb/epics-template/tree/master)

Also see [instructions for applying the native template](native_template).

### New non-native package.

To start packaging a new module.
Replace ```<packagename>``` and ```<version>``` as appropriate.
Note that debian package names must be lower case, and match ```[a-z0-9+-]+```.

First create an empty directory which will in turn host the directory with the source.
This is helpful as some commands executed in ```$HOME/dpack/<packagename>/<packagename>```
will create files in ```..``` (```$HOME/dpack/<packagename>```).

```
install -d $HOME/dpack/<packagename>
cd $HOME/dpack/<packagename>
```

Now fetch the source and rename to follow the Debian convention (NAME_VERSION.orig.tar.gz).
If compression other than gzip is used, simply preserve the extension,
or recompress (without extracting the tar).

```
wget http:://some,url/<packagename>-1.1.tar.gz
mv <packagename>-<packagename>.tar.gz <packagename>_<version>.orig.tar.gz
```

Now use git-buildpackage to track the original source on the 'upstream' branch,
and packaging work on the 'master' branch.

```
git init <packagename>
cd <packagename>
git-import-orig ../<packagename>_<version>.orig.tar.gz
```

If all goes will the working copy will now have the 'master' branch checked out.
Now apply the template

```
curl -L 'https://github.com/epicsdeb/epics-template/archive/master.tar.gz' \
| tar --strip-components=1 --exclude=README.md -xzv
sed -i -e 's|PACKAGENAME|<packagename>|g' debian/c*
sed -i -e 's|(1-1)|(<version>-1)|' debian/changelog
sed -i -e 's|lib<packagename>1|lib<packagename><version>|' debian/control
```

It will also be necessary to change package version from ```1-1``` to ```<version>-1``` in the ```debian/changelog``` and from ```lib<packagename>1``` to ```lib<packagename><version>``` in two places in debian/control.

This will become a regular activity when the upstream version number changes.

Now add and commit the template files.

```
git add debian
git commit -m 'Start debian/ packaging'
```

Now do a test build

```
git-buildpackage -b -us -uc
```

If this succeeds then check to see if all necessary files are included

```
find debian/epics-<packagename>-dev -not -type d
find debian/lib<packagename><version> -not -type d
```

If so, then great.  Otherwise it will be necessary to either adjust the install location, or create a custom install list for one or both of the binary packages (see the
[dh_install manpage](http://manpages.ubuntu.com/manpages/trusty/man1/dh_install.1.html)
) as a starting point.

When doing test builds to be installed locally it is helpful to temporarily (don't commit it) add a '~' to the end of the version number in ```debian/changelong```.
This will allow the final "production" build version to be considered higher than the test build,
so apt will upgrade to the "production" build when it appears.