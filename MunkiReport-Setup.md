With the release of MunkiReport 2.8.2 a [location module](https://github.com/munkireport/munkireport-php/tree/master/app/modules/location) has been added. pinpoint is the backend that provides that module with data. By default no changes are needed for pinpoint to work with MunkiReport however if you wish to make changes using the built in [[ Preferences | Preferences ]] that is supported.

_Note:_ Do **not** change the `CacheDir` [[ preference key | Preferences#supported-keys ]] as that will break reporting. 

### Setup (Manual)
For MunkiReport users it is recommended that you set `pinpoint` as an `update_for` your Munkireport package.

1. Download [pinpoint](https://github.com/clburlison/pinpoint/releases).
1. Import pinpoint with munkiimport

```bash
$ munkiimport ~/Downloads/pinpoint-0.0.3.pkg --update_for="Munkireport" --unattended_install
      Item name [pinpoint]: 
   Display name [pinpoint-0.0.3]: pinpoint
    Description: A corporate utility to help locate your Mac in case of theft.
        Version [0.0.3]: 
       Category: Utilities
      Developer: Clayton Burlison
       Catalogs [testing]:           

      Item name: pinpoint
   Display name: pinpoint
    Description: A corporate utility to help locate your Mac in case of theft.
        Version: 0.0.3
       Category: Utilities
      Developer: Clayton Burlison
       Catalogs: testing

Import this item? [y/n] y
Upload item to subdirectory path []: apps/pinpoint
Path /Users/Shared/munki_repo/pkgs/apps/pinpoint doesn't exist. Create it? [y/n] y
No existing product icon found.
Attempt to create a product icon? [y/n] n
Copying pinpoint-0.0.3.pkg to /Users/Shared/munki_repo/pkgs/apps/pinpoint/pinpoint-0.0.3.pkg...
Saving pkginfo to /Users/Shared/munki_repo/pkgsinfo/apps/pinpoint/pinpoint-0.0.3.plist...
Rebuild catalogs? [y/n] y
Rebuilding catalogs at /Users/Shared/munki_repo...
```

### Setup (AutoPkg)
For MunkiReport users it is recommended that you set `pinpoint` as an `update_for` your Munkireport package. If you are an AutoPkg user you can use the following instructions to setup AutoPkg:

1. Add the repo 

    ```bash
    autopkg repo-add https://github.com/autopkg/clburlison-recipes
    ```

1. Create an override recipe

    ```bash
    autopkg make-override pinpoint.munki
    ```

1. Modify your recipe override to include the `update_for` array inside of the `pkginfo` dictionary. 

    ```xml
    <key>update_for</key>
    <array>
    	<string>Munkireport</string>
    </array>
    ```

More information regarding AutoPkg and override files can be found on the [AutoPkg Wiki](https://github.com/autopkg/autopkg/wiki/Recipe-Overrides)