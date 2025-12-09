By default, this action will install the latest stable release of the [HashLink VM](https://hashlink.haxe.org) corresponding to the current host platform.  
You can customize the downloaded release with the following input:

## **version**: string
The version constraint of the HashLink VM (optional, defaults to `latest`).  
Allowed values are:

- `latest` or `*`: the latest stable release.
- `nightly`: the latest nightly build
- a loose version number: `1`, `1.15`, etc. This is equivalent to using the `>=` operator.
- a strict version number: `=1.0.0`, `=1.15.0`, etc.
- a version specification: `<=1`, `>1.15`, etc.

