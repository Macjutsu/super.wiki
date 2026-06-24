The built-in macOS software update mechanism has its own features and settings that may interfere with the `super` workflow and cause user confusion. While not required to use `super`, you should strongly consider deploying the Apple software update settings documented on this page.

## Manage Automatic Apple Software Updates

To avoid built-in automatic software updates from interfering with the `super` workflow, you may want to disable the automatic "installing" of system updates. (As a reminder, Apple's idea of "installing" system updates via this mechanism is to prompt the user via macOS notification to allow for the restart.) That being said, it's advisable to leave other automatic Apple software update features enabled, including the automatic downloading of macOS updates and the automatic installation of security updates.

To manage automatic Apple software update settings via MDM deploy a configuration profile with a payload for the `com.apple.SoftwareUpdate` preference domain containing the [appropriate payload keys](https://github.com/apple/device-management/blob/release/mdm/profiles/com.apple.SoftwareUpdate.yaml). The `super` repository contains a complete [example MDM configuration profile](https://github.com/Macjutsu/super/blob/main/Example-MDM/Software-Update-Automatic-Settings.mobileconfig) with the suggested automatic Apple software update settings.

__A software update configuration profile in Jamf Pro__

![A software update configuration profile in Jamf Pro](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Jamf-Pro-Software-Update-Profile.png)

## Disable Software Update Notifications

Users may be confused when presented with notifications from both the built-in Apple automatic software updates and `super`, as such you should consider disabling the automatic Apple software update notifications.

To disable automatic Apple software update notifications via MDM you deploy a configuration profile with a payload for the `com.apple.notificationsettings` preference domain and a custom managed client payload for the`com.apple.systempreferences` preference domain. The `super` repository contains a complete [example MDM configuration profile](https://github.com/Macjutsu/super/blob/main/Example-MDM/Software-Update-Disable-Notifications.mobileconfig) to disable automatic Apple software update notifications.

__A software update notifications configuration profile in Jamf Pro__

![A software update notifications configuration profile in Jamf Pro](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Jamf-Pro-Software-Update-Notifications1-Profile.png)

![A software update notifications configuration profile in Jamf Pro](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Jamf-Pro-Software-Update-Notifications2-Profile.png)
