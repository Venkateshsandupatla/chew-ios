fastlane documentation
----

# Installation

Make sure you have the latest version of the Xcode command line tools installed:

```sh
xcode-select --install
```

For _fastlane_ installation instructions, see [Installing _fastlane_](https://docs.fastlane.tools/#installing-fastlane)

# Available Actions

## iOS

### ios registring_app

```sh
[bundle exec] fastlane ios registring_app
```

Writting our first lane to produce the app in the app store connect

### ios create_certificate

```sh
[bundle exec] fastlane ios create_certificate
```

creating a certificate for developer

### ios create_provisionprofile

```sh
[bundle exec] fastlane ios create_provisionprofile
```

create a provision profile for our app

### ios get_dev_certs

```sh
[bundle exec] fastlane ios get_dev_certs
```

creating a new dev cert and profile for our app

### ios sync_signing_assets

```sh
[bundle exec] fastlane ios sync_signing_assets
```

signing Generating cert and profile using match 

### ios sync_device_info

```sh
[bundle exec] fastlane ios sync_device_info
```

Adding new iphone udid

### ios build_appstore

```sh
[bundle exec] fastlane ios build_appstore
```

build for appstore submission

### ios build_adhoc

```sh
[bundle exec] fastlane ios build_adhoc
```

build for Ad hoc submission

### ios distribute_to_appstore

```sh
[bundle exec] fastlane ios distribute_to_appstore
```

distributing_app to appstore

### ios release

```sh
[bundle exec] fastlane ios release
```

Release lane to appstore

----

This README.md is auto-generated and will be re-generated every time [_fastlane_](https://fastlane.tools) is run.

More information about _fastlane_ can be found on [fastlane.tools](https://fastlane.tools).

The documentation of _fastlane_ can be found on [docs.fastlane.tools](https://docs.fastlane.tools).
