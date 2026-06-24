If there is no actively logged-in user (the system is at the login window), then the default `super` workflow automatically downloads and installs any macOS updates requiring a restart. Conversely, if a user is actively logged in and the `super` workflow has successfully downloaded an update that requires a restart, then the default behavior is to ask the user if they want to restart now or defer until later.

Alternately, the installation or restart of any `super` workflow can be scheduled for a specific date and time. Only one scheduled installation workflow method can be enabled at a time. For computers with Apple silicon, [saved local authentication](https://github.com/Macjutsu/super/wiki/Apple-Silicon-Local-Credentials) or [saved MDM authentication](https://github.com/Macjutsu/super/wiki/Apple-Silicon-Jamf-Pro-API-Credentials) is required for scheduled installation workflows that target macOS updates or upgrades.

## Workflow Zero Date

All `super` workflows also have a zero date (and time) defined at the beginning of a `super` workflow. All day-based `super` options rely on the zero date as the "starting" time of the workflow. For example, if you have a days deadline option set for "2 days", the deadline would be active 2 days after zero day.

The default `super` behavior automatically sets the workflow zero date to the date (and time) when the workflow target is initially selected or a new Apple software update/upgrade becomes available. Alternately, there are a variety of [workflow scheduling options](https://github.com/Macjutsu/super/wiki/Workflow-Schedule-Behavior) that can modify the workflow zero date.

## Scheduled Install Days

Automatically install/restart the workflow target a specified number of days after the workflow zero date.

__Command option example:__  
`--scheduled-install-days=7`

__Command option disable example:__  
`--scheduled-install-days=X`

__Configuration Profile Example:__  
`<key>ScheduledInstallDays</key>`  
`<string>7</string>`

When an administrator-defined scheduled installation workflow is active, all other deferral and deadline features are disabled. As a default, the user will not be notified of the pending scheduled installation. However, you can specify scheduled installation reminders by configuring the `--scheduled-install-reminder` option documented later on this page.

Although it's not required, this option is specifically designed to work along with the [`--schedule-workflow-active`](https://github.com/Macjutsu/super/wiki/Workflow-Schedule-Behavior) option in order to specify a time of day for the scheduled installation.

__The scheduled install restart notification__

![The scheduled install restart notification](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Scheduled-Install-Restart-Notifiction.png)

## Scheduled Install Date

Automatically install/restart the workflow target at a specific date and time.

__Command option example:__  
`--scheduled-install-date=2024-10-02:10:15`

__Command option disable example:__  
`--scheduled-install-date=X`

__Configuration Profile Example:__  
`<key>ScheduledInstallDate</key>`  
`<string>2024-10-02:10:15</string>`

At a minimum, you must always specify "YYYY-MM-DD". Hours are represented by a 24-hour clock, and any non-specified hours or minutes are rounded to "00".

When an administrator-defined scheduled installation workflow is active, all other deferral and deadline features are disabled. As a default, the user will not be notified of the pending scheduled installation. However, you can specify scheduled installation reminders by configuring the `--scheduled-install-reminder` option documented later on this page.

If you do not specify a time with this option, it's specifically designed to work along with the [`--schedule-workflow-active`](https://github.com/Macjutsu/super/wiki/Workflow-Schedule-Behavior) option in order to specify a time of day for the scheduled installation.

__The scheduled install restart notification__

![The scheduled install restart notification](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Scheduled-Install-Restart-Notifiction.png)

## Scheduled Install User Choice

Allow the end user to select a specific date and time to automatically install/restart the workflow target.

__Command option example:__  
`--scheduled-install-user-choice`

__Command option disable example:__  
`--scheduled-install-user-choice-off`

__Configuration Profile Example:__  
`<key>ScheduledInstallUserChoice</key>`  
`<true/>`

If other [days deadlines](https://github.com/Macjutsu/super/wiki/Days-Deadlines) or [date deadlines](https://github.com/Macjutsu/super/wiki/Date-Deadlines) options are also specified, the user is not allowed to select a scheduled install past the soonest deadline. However, once a user selected scheduled installation workflow is active, all other deferral and deadline features are disabled.

When the user completes a scheduled install selection, they are immediately presented with the schedule install reminder dialog. You can specify additional scheduled installation reminders by configuring the `--scheduled-install-reminder` option documented later on this page.

Although it's not required, this option is specifically designed to work along with the [`--schedule-workflow-active`](https://github.com/Macjutsu/super/wiki/Workflow-Schedule-Behavior) option to automatically adjust any user-selected date and time so that it falls within a scheduled workflow active time frame.

__The scheduled install button in an update dialog__

![The scheduled install button in an update dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Scheduled-Install-User-Choice-Update-Dialog.png)

__The scheduled install user choice dialog__

![The scheduled install user choice dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Scheduled-Install-User-Choice-Dialog.png)

__The scheduled install user choice with a deadline dialog__

![The scheduled install user choice with a deadline dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Scheduled-Install-User-Choice-Deadline-Dialog.png)

__The scheduled install user choice reminder dialog__

![The scheduled install user choice reminder dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Scheduled-Install-User-Choice-Reminder-Dialog.png)

__The scheduled install restart notification__

![The scheduled install restart notification](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Scheduled-Install-Restart-Notifiction.png)

## Scheduled Install Reminders

Display reminder dialogs at specified minutes prior to the scheduled installation date and time.

__Command option example:__  
`--scheduled-install-reminder=120,60,5`

__Command option disable example:__  
`--scheduled-install-reminder=X`

__Configuration Profile Example:__  
`<key>ScheduledInstallReminder</key>`  
`<string>120,60,5</string>`

The time selections are specified with one or more numbers of minutes that are comma separated with no spaces. Times less than 2 minutes or more than 10080 minutes (1 week) are rounded accordingly.

This option requires that you have also specified at least one of the other scheduled installation options. 

If the `--scheduled-install-user-choice` option is also specified, then the scheduled install reminder dialog also shows a button allowing the user to reschedule their previously selected installation.

__The scheduled install days/date reminder dialog__

![The scheduled install days/date reminder dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Scheduled-Install-Days-Date-Reminder-Dialog.png)

__The scheduled install user choice reminder dialog__

![The scheduled install user choice reminder dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Scheduled-Install-User-Choice-Reminder-Dialog.png)

## Delete All Scheduled Install Options

Remove all scheduled installation options.

__Command option example:__  
`--scheduled-install-delete-all`

This option cannot be set via a MDM configuration profile. However, any other scheduled installation options that are specified via [a `super` MDM configuration profile](https://github.com/Macjutsu/super/wiki/Configure-and-Deploy#mdm-configuration-profile) remain in effect.
