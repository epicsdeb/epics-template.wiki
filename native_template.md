### New native package.

To start packaging a new module.
Replace ```<packagename>``` and ```<version>``` as appropriate.
Note that debian package names must be lower case, and match ```[a-z0-9+-]+```.

This example assumes that the module sources already exists in a git repository.

First create an empty directory which will in turn host the directory with the source.
This is helpful as some commands executed in ```$HOME/dpack/<packagename>/<packagename>```
will create files in ```..``` (```$HOME/dpack/<packagename>```).

```
install -d $HOME/dpack/<packagename>
cd $HOME/dpack/<packagename>
```

Now clone the source.

```
git clone http:://some,url/<packagename>.git <packagename>
cd <packagename>
```

```
curl -L 'https://github.com/epicsdeb/epics-template/archive/native.tar.gz' \
| tar --strip-components=1 --exclude=README.md -xzv
sed -i -e 's|PACKAGENAME|<packagename>|g' debian/c*
sed -i -e 's|(1)|(<version>)|' debian/changelog
sed -i -e 's|lib<packagename>1|lib<packagename><version>|' debian/control
```

It will also be necessary to change package version from ```1``` to ```<version>``` in the ```debian/changelog``` and from ```lib<packagename>1``` to ```lib<packagename><version>``` in two places in debian/control.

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