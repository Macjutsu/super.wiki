If there is no actively logged-in user (the system is at the login window), then [the default `super` workflow](https://github.com/Macjutsu/super/wiki/Alternate-Workflows) automatically downloads and installs any macOS updates requiring a restart. Conversely, if a user is actively logged in and the `super` workflow has successfully downloaded an update that requires a restart, then the default behavior is to ask the user if they want to restart now or defer until later.

Count deadlines allow you to specify the maximum number of user deferrals allowed. There are three types of count deadlines: focus, soft, and hard. You can set a focus count deadline along with a soft count deadline or a hard count deadline. In other words, you cannot have both a soft count deadline and a hard count deadline at the same time.

Also, keep in mind that these deferral options do not specify when a `super` workflow is started or active. As such, there are a variety of other [workflow scheduling options](https://github.com/Macjutsu/super/wiki/Workflow-Schedule-Behavior) that can be used to ensure that deferred dialogs and notifications fall within your specified times.

## Focus Count Deadline

The maximum number of automatic deferrals allowed if the system is in user-enabled Focus/Do Not Disturb or when a process has requested that the display not go to sleep (for example, during an active meeting). Once the focus count deadline has been met, the update restart dialogs always appear even if the user is in Focus/Do Not Disturb.

__Command option example:__  
`--deadline-count-focus=5`

__Command option disable example:__  
`--deadline-count-focus=X`

__Configuration profile example:__  
`<key>DeadlineCountFocus</key>`  
`<string>5</string>`

The `--deadline-count-focus` deadline count must be met before the `--deadline-count-soft` or `--deadline-count-hard` deadline counters are started. Also, other maximum [days deadlines](https://github.com/Macjutsu/super/wiki/Days-Deadlines) or [date deadlines](https://github.com/Macjutsu/super/wiki/Date-Deadlines) that have passed can override the focus count deadline.

You should also consider setting the [`--deferral-timer-focus`](https://github.com/Macjutsu/super/wiki/Deferral-Behavior) option; otherwise, the focus deferral timer is based on [the default deferral timer](https://github.com/Macjutsu/super/wiki/Deferral-Behavior).

When using the [`--test-mode`](https://github.com/Macjutsu/super/wiki/Testing-and-Validation) option, you can simulate being past the maximum focus count deadline by specifying a value of "0":  
`--deadline-count-focus=0`

## Soft Count Deadline

The maximum number of user-selected deferrals allowed before showing a soft deadline dialog. A soft deadline displays an interactive update restart dialog indicating that no more deferrals are allowed.

__Command option example:__  
`--deadline-count-soft=5`

__Command option disable example:__  
`--deadline-count-soft=X`

__Configuration profile example:__  
`<key>DeadlineCountSoft</key>`  
`<string>5</string>`

If you also use the `--deadline-count-focus` option, then its deadline count must be met before the `--deadline-count-soft` deadline counter is started. Also, the `--deadline-count-soft` option cannot be used along with the `--deadline-count-hard` option as logically there can only be one behavior after the maximum number of user deferrals has been met. Finally, other maximum [days deadlines](https://github.com/Macjutsu/super/wiki/Days-Deadlines) or [date deadlines](https://github.com/Macjutsu/super/wiki/Date-Deadlines) that have passed can override the soft count deadline.

When using the [`--test-mode`](https://github.com/Macjutsu/super/wiki/Testing-and-Validation) option, you can simulate being past the maximum soft count deadline by specifying a value of "0":  
`--deadline-count-soft=0`

__The count deadline update dialog__

![The count deadline update dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Count-Deadline-Update-Dialog.png)

__The soft count deadline dialog__

![The soft count deadline dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Count-Deadline-Soft-Dialog.png)

## Hard Count Deadline

The maximum number of user-selected deferrals allowed before the computer automatically restarts for updates without asking the user for approval. However, the user is notified that a restart is pending.

__Command option example:__  
`--deadline-count-hard=5`

__Command option disable example:__  
`--deadline-count-hard=X`

__Configuration profile example:__  
`<key>DeadlineCountHard</key>`  
`<string>5</string>`

If you also use the `--deadline-count-focus` option, then its deadline count must be met before the `--deadline-count-hard` deadline counter is started. Also, the `--deadline-count-hard` option cannot be used along with the `--deadline-count-soft` option as logically there can only be one behavior after the maximum number of user deferrals has been met. Finally, other maximum [days deadlines](https://github.com/Macjutsu/super/wiki/Days-Deadlines) or [date deadlines](https://github.com/Macjutsu/super/wiki/Date-Deadlines) that have passed can override the hard count deadline.

When using the [`--test-mode`](https://github.com/Macjutsu/super/wiki/Testing-and-Validation) option, you can simulate being past the maximum hard count deadline by specifying a value of "0":  
`--deadline-count-hard=0`

__The count deadline update dialog__

![The count deadline update dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Count-Deadline-Update-Dialog.png)

__The hard count deadline restart notification__

![The hard count deadline restart notification](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Count-Deadline-Hard-Notifiction.png)

## Apple Silicon User Authentication

For computers with Apple silicon, [saved local authentication](https://github.com/Macjutsu/super/wiki/Apple-Silicon-Local-Credentials) or [saved MDM authentication](https://github.com/Macjutsu/super/wiki/Apple-Silicon-Jamf-Pro-API-Credentials) is required to enforce deadline workflows that target macOS updates or upgrades. Therefore, if you do not specify a saved authentication option, and the workflow target is a macOS update or upgrade, then the user is prompted for their local password even if a soft or hard date deadline has passed.

__The count deadline authentication dialog__

![The count deadline authentication dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Count-Deadline-Authentication-Dialog.png)

## Restart All Deadline Counters

Use this option to restart all active deadline counters, thus allowing for the maximum number of deferrals again. This option cannot be set via a MDM configuration profile.

__Command option example:__  
`--deadline-count-restart-all`

## Delete All Count Deadlines

Delete all locally set count deadlines, thus returning to the default behavior of an unlimited number of deferrals.

__Command option example:__  
`--deadline-count-delete-all`

This option cannot be set via a MDM configuration profile. However, any other deadline options that are specified via [a `super` MDM configuration profile](https://github.com/Macjutsu/super/wiki/Configure-and-Deploy#mdm-configuration-profile) remain in effect.
