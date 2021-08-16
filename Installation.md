## Release Package Ids

Please review the [Releases](https://github.com/tsalb/lwc-utils/releases) page for updates about each release.

Name                      | Package Id           | Version
------------------------- | -------------------- | -------
LWC Utils - Core          | `04t1Q000001MRtvQAG` | `1.8.0`
LWC Utils - Recipes       | `04t1Q000001MRu0QAG` | `1.8.0`

Note that `Recipes` will always depend on `Core` being installed first.

### Install via URL

Use the following partial url to target which org you want to install these in:

```
/packaging/installPackage.apexp?p0=insert_the_package_id_from_above_here
```

Sample prod URL:

```
https://login.salesforce.com/packaging/installPackage.apexp?p0=04t1Q000001MRtvQAG
```

### Install via Unlocked 2nd Gen Package

Sample prod cli cmd:

```
sfdx force:package:install --package 04t1Q000001MRtvQAG -u prod -w 30
```

### Install Recipes:

For first timers, I **strongly recommend** you install this in a fresh scratch org **after** you install `core`. 

> **Note**: Recipes is marked as `beta` so that it cannot be installed in production. The below example would install into a [scratch org](https://github.com/trailheadapps/lwc-recipes#installing-the-app-using-a-scratch-org) named `lwcutils`.

```
sfdx force:package:install --package 04t1Q000001MRu0QAG -u lwcutils -w 30
```
