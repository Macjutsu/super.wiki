If there is no actively logged-in user (the system is at the login window), then the default `super` workflow automatically downloads and installs any macOS updates requiring a restart. Conversely, if a user is actively logged in and the `super` workflow has successfully downloaded an update that requires a restart, then the default behavior is to ask the user if they want to restart now or defer until later.

Regardless of the user being logged in or not, there are a variety of reasons why `super` may automatically defer the update workflow until a later time. For example, if `super` detects an error, then it automatically defers until later. More commonly, though, an active user is choosing to defer an update restart until later.

Also, keep in mind that these deferral options do not specify when the `super` workflow is started or active. As such, there are a variety of other [workflow scheduling options](https://github.com/Macjutsu/super/wiki/Workflow-Schedule-Behavior) that can be used to ensure that deferred dialogs and notifications fall within your specified times. If a deferral time is not possible given any other [days deadlines](https://github.com/Macjutsu/super/wiki/Days-Deadlines), [date deadlines](https://github.com/Macjutsu/super/wiki/Date-Deadlines), [workflow schedule options](https://github.com/Macjutsu/super/wiki/Workflow-Schedule-Behavior), or [scheduled install](https://github.com/Macjutsu/super/wiki/Scheduled-Install) then the deferral time is adjusted to match the closest appropriate time. These automatic adjustments always show as warnings in the super.log.

## Setup Assistant Deferral

If `super` is installed during new system provisioning then it automatically defers the start of any workflow until later.

Specifically, `super` looks for the macOS Setup Assistant "done file". If that file is not present on the system then the `super` workflow will automatically defer based on the `--deferral-timer-default` option or the default of 60 minutes.

In other words, it's safe to install `super` during macOS onboarding (including [Automatic Device Enrollment](https://support.apple.com/guide/deployment/automated-device-enrollment-management-dep73069dd57) workflows) so that it's ready for use on new systems as soon as possible.

## Managed Software Update Deferral

The `super` workflow respects built-in system [managed software update deferrals](https://support.apple.com/guide/deployment/install-and-enforce-software-updates-depd30715cbb). In other words, `super` does not download or install (but it does report to the super.log) software updates that have been deferred due to managed software update settings that are enforced via MDM configuration profiles. In this case, the `super` workflow assumes that there is no available update target and will automatically defer based on the `--deferral-timer-workflow-relaunch` option or the default workflow relaunch time which is set to 360 minutes (6 hours).

## Automatic macOS Update Download Deferral

If the workflow target is a [macOS minor update (not a macOS major upgrade)](https://support.apple.com/guide/deployment/about-software-updates-depc4c80847a) and [built-in system automatic macOS update downloads are enabled](https://support.apple.com/guide/deployment/install-and-enforce-software-updates-depd30715cbb) (either locally via System Settings or via MDM configuration profiles), then the `super` workflow will automatically defer until the system has automatically downloaded the macOS update. In this case, the `super` workflow will automatically defer based on the `--deferral-timer-default` option or the default of 60 minutes.

Further, the built-in system automatic macOS update download includes a mandatory incremental rollout mechanism that often prevents the system from downloading the update until a few days after its initial release. In other words, the `super` workflow may have to wait several days for the system to choose when to automatically download new macOS updates.

Keep in mind, there are several other workflow options that may override this automatic deferral behavior, including the [`--workflow-install-now`](https://github.com/Macjutsu/super/wiki/User-Initiated-Workflows) option, any [scheduled installations](https://github.com/Macjutsu/super/wiki/Scheduled-Install), and any pending [days deadlines](https://github.com/Macjutsu/super/wiki/Days-Deadlines) or [date deadlines](https://github.com/Macjutsu/super/wiki/Date-Deadlines) that are within 24 hours of ending.

## Default Deferral Timer

The number of minutes to defer until the next update or install workflow attempt.

__Command option example:__  
`--deferral-timer-default=120`

__Command option disable example:__  
`--deferral-timer-default=X`

__Configuration profile example:__  
`<key>DeferralTimerDefault</key>`  
`<string>120</string>`

The most visible deferral event is when the user is presented with a dialog that allows them to defer a restart or installation. However, the default deferral timer is also used for all other active workflow deferral events unless specified by another specific deferral timer option.

Using this option overrides the default deferral time, which is set to 60 minutes (1 hour). Times less than 2 minutes or more than 10080 minutes (1 week) are rounded accordingly.

__The default deferral button in an update dialog__

![The default deferral button in an update dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Install-macOS-Update-Upgrade-Dialog.png)

## Menu Deferral Timer

Display a pop-up menu in the non-deadline restart or install dialog that allows the user to select from a pre-defined list of deferral times.

__Command option example:__  
`--deferral-timer-menu=5,30,60,120`

__Command option disable example:__  
`--deferral-timer-menu=X`

__Configuration profile example:__  
`<key>DeferralTimerMenu</key>`  
`<string>5,30,60,120</string>`

The time selections are specified with one or more numbers of minutes that are comma separated with no spaces. Times less than 2 minutes or more than 10080 minutes (1 week) are rounded accordingly. Further, regardless of the order you specify in this option, the times are always resorted from shortest to longest.

Finally, if an inactive dialog times out due to [a dialog timeout option](https://github.com/Macjutsu/super/wiki/Dialog-Timeouts), then the default deferral timer is always selected.

__The deferral menu in an update dialog__

![The deferral menu in an update dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Deferral-Menu-Update-Dialog.png)

## Focus Deferral Timer

The number of minutes to defer automatically if the user has enabled Focus/Do Not Disturb or when a process has requested that the display not go to sleep (for example, during an active meeting).

__Command option example:__  
`--deferral-timer-focus=120`

__Command option disable example:__  
`--deferral-timer-focus=X`

__Configuration profile example:__  
`<key>DeferralTimerFocus</key>`  
`<string>120</string>`

With this option, you must also specify at least one of the deadline focus options: [`--deadline-count-focus`](https://github.com/Macjutsu/super/wiki/Count-Deadlines), [`--deadline-days-focus`](https://github.com/Macjutsu/super/wiki/Days-Deadlines), or [`--deadline-date-focus`](https://github.com/Macjutsu/super/wiki/Date-Deadlines). Times less than 2 minutes or more than 10080 minutes (1 week) are rounded accordingly.

## Error Deferral Timer

The number of minutes to defer if `super` detects an error in the workflow (for example, network or MDM connectivity issues).

__Command option example:__  
`--deferral-timer-error=120`

__Command option disable example:__  
`--deferral-timer-error=X`

__Configuration profile example:__  
`<key>DeferralTimerError</key>`  
`<string>120</string>`

Using this option overrides the default error deferral time, which is set to the same value as the `--deferral-timer-default` option. Times less than 2 minutes or more than 10080 minutes (1 week) are rounded accordingly.

## Workflow Relaunch Deferral Timer

The number of minutes to defer if there is currently no workflow target (like a pending macOS update or upgrade).

__Command option example:__  
`--deferral-timer-workflow-relaunch=1440`

__Command option disable example:__  
`--deferral-timer-workflow-relaunch=X`

__Configuration profile example:__  
`<key>DeferralTimerWorkflowRelaunch</key>`  
`<string>1440</string>`

Using this option overrides the default workflow relaunch time, which is set to 360 minutes (6 hours). Times less than 2 minutes or more than 43200 minutes (30 days) are rounded accordingly.

## Reset All Deferral Timers

Reset all locally set deferral timer options to their default setting.

__Command option example:__  
`--deferral-timer-reset-all`

This option cannot be set via a MDM configuration profile. However, any other deferral options that are specified via [a `super` MDM configuration profile](https://github.com/Macjutsu/super/wiki/Configure-and-Deploy#mdm-configuration-profile) remain in effect.

