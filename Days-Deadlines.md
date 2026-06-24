If there is no actively logged-in user (the system is at the login window), then [the default `super` workflow](https://github.com/Macjutsu/super/wiki/Alternate-Workflows) automatically downloads and installs any macOS updates requiring a restart. Conversely, if a user is actively logged in and the `super` workflow has successfully downloaded an update that requires a restart, then the default behavior is to ask the user if they want to restart now or defer until later.

Days deadlines allow you to specify the maximum number of days after that the user is allowed to defer after the workflow zero day. You can set multiple days deadlines with one of each type: focus, soft, and hard.

Also, keep in mind that these deferral options do not specify when a `super` workflow is started or active. As such, there are a variety of other [workflow scheduling options](https://github.com/Macjutsu/super/wiki/Workflow-Schedule-Behavior) that can be used to ensure that deferred dialogs and notifications fall within your specified times.

## Workflow Zero Date

All `super` workflows also have a zero date (and time) defined at the beginning of a `super` workflow. All day-based `super` options rely on the zero date as the "starting" time of the workflow. For example, if you have a days deadline option set for "2 days", the deadline would be active 2 days after zero day.

The default `super` behavior automatically sets the workflow zero date to the date (and time) when the workflow target is initially selected or a new Apple software update/upgrade becomes available. Alternately, there are a variety of [workflow scheduling options](https://github.com/Macjutsu/super/wiki/Workflow-Schedule-Behavior) that can modify the workflow zero date.

## Focus Days Deadline

The maximum number of days that automatic deferrals are allowed if the system is in user-enabled Focus/Do Not Disturb or when a process has requested that the display not go to sleep (for example, during an active meeting). After the focus days deadline has passed, the update restart dialogs always appear even if the user is in Focus/Do Not Disturb.

__Command option example:__  
`--deadline-days-focus=3`

__Command option disable example:__  
`--deadline-days-focus=X`

__Configuration Profile Example:__  
`<key>DeadlineDaysFocus</key>`  
`<string>3</string>`

When used along with the `--deadline-days-soft` or `--deadline-days-hard` options, logically the `--deadline-days-focus` value must always be the least number of days. Also, other maximum [count deadlines](https://github.com/Macjutsu/super/wiki/Count-Deadlines) or [date deadlines](https://github.com/Macjutsu/super/wiki/Date-Deadlines) that have passed can override the focus days deadline.

You should also consider setting the [`--deferral-timer-focus`](https://github.com/Macjutsu/super/wiki/Deferral-Behavior) option, otherwise the focus deferral timer is based on [the default deferral timer](https://github.com/Macjutsu/super/wiki/Deferral-Behavior).

When using the [`--test-mode`](https://github.com/Macjutsu/super/wiki/Testing-and-Validation) option, you can simulate being past the maximum focus days deadline by specifying a value of "0":  
`--deadline-days-focus=0`

## Soft Days Deadline

The maximum number of deferral days allowed before showing a soft deadline dialog. A soft deadline displays an interactive update restart dialog indicating that no more deferrals are allowed.

__Command option example:__  
`--deadline-days-soft=5`

__Command option disable example:__  
`--deadline-days-soft=X`

__Configuration Profile Example:__  
`<key>DeadlineDaysSoft</key>`  
`<string>5</string>`

When used along with the `--deadline-days-focus` or `--deadline-days-hard` options, logically the `--deadline-days-soft` value must always be more than the `--deadline-days-focus` value and less than the `--deadline-days-hard` value. Also, other maximum [count deadlines](https://github.com/Macjutsu/super/wiki/Count-Deadlines) or [date deadlines](https://github.com/Macjutsu/super/wiki/Date-Deadlines) that have passed can override the soft days deadline.

The date and time display can also be [customized via script parameters](https://github.com/Macjutsu/super/wiki/Display-Language).

When using the [`--test-mode`](https://github.com/Macjutsu/super/wiki/Testing-and-Validation) option, you can simulate being past the maximum soft days deadline by specifying a value of "0":  
`--deadline-days-soft=0`

__The days/date deadline update dialog__

![The days/date deadline update dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Days-Date-Deadline-Update-Dialog.png)

__The soft days/date deadline dialog__

![The soft days/date deadline dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Days-Date-Deadline-Soft-Dialog.png)

## Hard Days Deadline

The maximum number of days allowed before the computer automatically restarts for updates without asking the user for approval. However, the user is notified that a restart is pending.

__Command option example:__  
`--deadline-days-hard=7`

__Command option disable example:__  
`--deadline-days-hard=X`

__Configuration Profile Example:__  
`<key>DeadlineDaysHard</key>`  
`<string>7</string>`

When used along with the `--deadline-days-focus` or `--deadline-days-soft` options, logically the `--deadline-days-hard` value must always be the most number of days. Also, other maximum [count deadlines](https://github.com/Macjutsu/super/wiki/Count-Deadlines) or [date deadlines](https://github.com/Macjutsu/super/wiki/Date-Deadlines) that have passed can override the soft days deadline.

The date and time display can also be [customized via script parameters](https://github.com/Macjutsu/super/wiki/Display-Language).

When using the [`--test-mode`](https://github.com/Macjutsu/super/wiki/Testing-and-Validation) option, you can simulate being past the maximum hard days deadline by specifying a value of "0":  
`--deadline-days-hard=0`

__The days/date deadline update dialog__

![The days/date deadline update dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Days-Date-Deadline-Update-Dialog.png)

__The hard days/date deadline restart notification__

![The hard days/date deadline restart notification](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Days-Date-Deadline-Hard-Notifiction.png)

## Apple Silicon User Authentication

For computers with Apple silicon, [saved local authentication](https://github.com/Macjutsu/super/wiki/Apple-Silicon-Local-Credentials) or [saved MDM authentication](https://github.com/Macjutsu/super/wiki/Apple-Silicon-Jamf-Pro-API-Credentials) is required to enforce deadline workflows that target macOS updates or upgrades. Therefore, if you do not specify a saved authentication option, and the workflow target is a macOS update or upgrade, then the user is prompted for their local password even if a soft or hard date deadline has passed.

__The days/date deadline authentication dialog__

![The days/date deadline authentication dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Days-Date-Deadline-Authentication-Dialog.png)

## Restart All Days Deadlines

Use this option to restart the automatically selected zero-day date and time, thus allowing for the maximum number of days allowed for deferral again.

__Command option example:__  
`--deadline-days-restart-all`

This option cannot be set via a MDM configuration profile. However, if you also use the [`--workflow-zero-date-manual`](https://github.com/Macjutsu/super/wiki/Alternate-Workflows) option to override the automatically selected zero day, this also overrides the restart days deadlines option.

## Delete All Days Deadlines

Delete all locally set maximum days deadlines, thus returning to the default of an unlimited number of days allowed for deferrals.

__Command option example:__  
`--deadline-days-delete-all`

This option cannot be set via a MDM configuration profile. However, any other deadline options that are specified via [a `super` MDM configuration profile](https://github.com/Macjutsu/super/wiki/Configure-and-Deploy#mdm-configuration-profile) remain in effect.
