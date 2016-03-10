# Templates for Debian packaging of an EPICS support module

This repository (excluding this README.md) constitutes a template for packaging an EPICS support module for Debian Linux.

Two variations are provided depending on how the packaging files are tracked.

## References

* [Setting up to start packaging](user_setup).

## Native package

When the packaging files ('debian/' sub-directory) is tracked along with the module source.
In this case there is no distinction between the version of the module and version of the package.
This is suitable when the module author has also done the packaging.

This is denoted by a version number without a dash '-'.

Also see [instructions for applying the native template](native_template) to a new module.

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

Also see [instructions for applying the non-native template](master_template) to a new module.
