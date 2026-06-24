S.U.P.E.R.M.A.N. (or just `super`) enforces [macOS minor updates and macOS major upgrades](https://support.apple.com/guide/deployment/about-software-updates-depc4c80847a) via multiple workflows that vary based on the system's current macOS version and CPU architecture. At this time there is no method in any version of macOS to programmatically install [Mac App Store updates](https://support.apple.com/guide/app-store/update-apps-fir9b01adda3) or [Studio Display Firmware Updates](https://support.apple.com/en-us/HT213110).

## Mac Computers With Intel

- macOS 11 or newer.
- The `super` script must run with system (root) privileges, but no additional credentials or MDM service is required.

## Mac Computers With Apple Silicon

- The `super` script must run with system (root) privileges.
- To enforce automatic macOS updates or upgrades __via local authentication requires__ providing `super` with the [local credentials of an existing account](https://github.com/Macjutsu/super/wiki/Apple-Silicon-Local-Credentials).
- To enforce automatic macOS updates or upgrades __via Jamf Pro MDM requires__ macOS 11.5 or newer, Jamf Pro 10.35 or newer, and providing `super` with [Jamf Pro API credentials](https://github.com/Macjutsu/super/wiki/Apple-Silicon-Jamf-Pro-API-Credentials).

### If no credentials are provided to`super` then macOS updates or upgrades can not be enforced on Mac computers with Apple silicon. In this case `super` prompts the user to provide their local account password.

__The `super` user authentication dialog__

![The `super` user authentication dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Example-User-Authentication-Dialog.png)

## Reinstall or Update `super` Itself

New versions of `super` can always be installed on top of older versions. The `super` script automatically installs itself (and various other accoutrements) anytime it's run from outside its working folder __/Library/Management/super/__. To reinstall or update `super` itself, simply run the script again from outside its working folder. While updating `super` to a new version is always recommended, reinstalling the same version of `super` almost never solves workflow issues. [Other troubleshooting methods](https://github.com/Macjutsu/super/wiki/Troubleshooting) are often more successful than simply reinstalling `super`.

In the same vein, while updating `super` is quite simple, there are often significant changes between `super` versions that require you to reconsider your specific `super` configurations. A major version upgrade (like 4.x to 5.x) of `super` indicates significant configuration changes such that settings for an older version of `super` are not compatible. If you have a working configuration for `super` version 3.0 you can upgrade your settings to support `super` version 5.x. There is no upgrade path for versions of `super` prior to version 3.0.

- __Many `super` 4.x command line options and managed preferences are NOT compatible with `super` 5.1.x__
- __Most `super` 3.0 command line options and managed preferences are NOT compatible with `super` 5.1.x__
- __Previously saved `super` 3.0 and 4.x Apple silicon authentication credentials are automatically migrated the first time `super` 5.1.x runs.__
- Refer to this [spreadsheet (tab separated values) for migrating `super` command line options](https://github.com/Macjutsu/super/blob/main/Super-Friends/super-migration-options-v5.1.0.tsv).
- Refer to this [spreadsheet (tab separated values) for migrating `super` managed preferences](https://github.com/Macjutsu/super/blob/main/Super-Friends/super-migration-managed-preferences-v5.1.0.tsv).
- Updated [example MDM configuration profiles](https://github.com/Macjutsu/super/tree/main/Example-MDM).
- Updated [Jamf Pro External Application Custom Schema](https://github.com/Macjutsu/super/blob/main/Example-MDM/Jamf-Pro-External-Application-Custom-Schema-com.macjutsu.super-v5.1.0.json).
- Updated [Jamf Pro Extension Attribute scripts](https://github.com/Macjutsu/super/tree/main/Super-Friends).
