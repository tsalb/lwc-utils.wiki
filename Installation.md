## With Unlocked Packages

### Core:

> **IMPORTANT NOTE:** Always review the [Releases](https://github.com/tsalb/lwc-utils/releases) page for any detailed information.

Version [1.7.0](https://github.com/tsalb/lwc-utils/releases/tag/1.7.0) (`04t1Q000001MRsYQAW`)

- [Sandbox Install URL](https://test.salesforce.com/packaging/installPackage.apexp?p0=04t1Q000001MRsYQAW)

- [Prod Install URL](https://login.salesforce.com/packaging/installPackage.apexp?p0=04t1Q000001MRsYQAW)

### Recipes:

If you're working with this library for the first time, I **strongly recommend** you install this in a sandbox **after** you install `core`. To protect you, this unlocked package is marked as `beta` so that it cannot be installed in production.

- [Sandbox Install URL](https://test.salesforce.com/packaging/installPackage.apexp?p0=04t1Q000001MRsdQAG) (`04t1Q000001MRsdQAG`)

## With Source Code to your Sandbox

Clone it down and navigate to it
```
git clone https://github.com/tsalb/lwc-utils
cd lwc-utils
```

Deploy `core`
```
sfdx force:source:deploy -p utils-core
```

Optionally, deploy `recipes`
```
sfdx force:source:deploy -p utils-recipes
```

And use your preferred tool to move these to production.

Please refer to `utils-core/main/default` for all metadata required to move these components to a Production org.