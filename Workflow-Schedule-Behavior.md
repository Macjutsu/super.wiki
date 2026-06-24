The default `super` workflow behavior is to always remain "active" until the workflow target is accomplished as soon as possible. However, when `super` first selects a target, it might not be appropriate to start the workflow. Also, many environments prefer to schedule "maintenance windows" for workflows that need to interrupt the user. As such, `super` can be configured to delay the start of a workflow or to only run workflows during specific weekdays and times.

## Schedule Workflow Active

Only allow the `super` workflow to be active at specific weekdays and times.

__Command option example:__  
`--schedule-workflow-active=TUE:13:00-17:00,WED:13:00-17:00,THU:13:00-17:00`

__Command option disable example:__  
`--schedule-workflow-active=X`

__Configuration Profile Example:__  
`<key>ScheduleWorkflowActive</key>`  
`<string>TUE:13:00-17:00,WED:13:00-17:00,THU:13:00-17:00</string>`

Each schedule workflow active time frame must be specified using the following format `DAY:hh:mm-hh:mm` where weekdays are defined as `MON|TUE|WED|THU|FRI|SAT|SUN` and times are in 24-hour format. Multiple time frames are separated by a comma with no spaces.

For example, if you want `super` to only be active on the afternoons during the middle of the work week, then you would specify `--schedule-workflow-active=TUE:13:00-17:00,WED:13:00-17:00,THU:13:00-17:00`. Also, you can specify multiple time frames for any weekday. For example, if you want `super` to only be active during non-business hours on Monday, then for that weekday, you would specify multiple time frames around your normal work hours like so, `MON:00:00-09:00,MON:17:00-23:59`.

Enabling this option directly affects other `super` workflow timing features and options, including any other [days deadlines](https://github.com/Macjutsu/super/wiki/Days-Deadlines), [date deadlines](https://github.com/Macjutsu/super/wiki/Date-Deadlines), workflow schedule options, or [scheduled installations](https://github.com/Macjutsu/super/wiki/Scheduled-Install). In most cases, `super` can automatically adjust workflow timings to fit within the scheduled active time frames. These automatic adjustments always show as warnings in the super.log.

## Setup Assistant Deferral

If `super` is installed during new system provisioning, then it automatically defers the start of any workflow until later. Specifically, `super` looks for the macOS Setup Assistant "done file". If that file is not present on the system, then the `super` workflow will automatically defer based on the [`--deferral-timer-default`](https://github.com/Macjutsu/super/wiki/Deferral-Behavior) option or the default of 60 minutes.

In other words, it's safe to install `super` during macOS onboarding (including [Automatic Device Enrollment](https://support.apple.com/guide/deployment/automated-device-enrollment-management-dep73069dd57) workflows) so that it's ready for use on new systems as soon as possible.

## Schedule Deferred Start File

Automatically defer the `super` workflow until the specified file is not found.

__Command option example:__  
`--schedule-deferred-start-file=/local/path`

__Command option disable example:__  
`--schedule-deferred-start-file=X`

__Configuration Profile Example:__  
`<key>ScheduleDeferredStartFile</key>`  
`<string>/local/path</string>`

This option allows for `super` to be safely installed during extended macOS onboarding workflows (like [Jamf Setup Manager](https://github.com/jamf/setup-manager), [Setup-Your-Mac](https://github.com/setup-your-mac/Setup-Your-Mac), or [Octory](https://octory.io)). In this case, the `super` workflow will automatically defer based on the [`--deferral-timer-default`](https://github.com/Macjutsu/super/wiki/Deferral-Behavior) option or the default of 60 minutes.

## Workflow Zero Date

All `super` workflows also have a zero date (and time) defined at the beginning of a `super` workflow. All day-based `super` options rely on the zero date as the "starting" time of the workflow. For example, if you have a [days deadline](https://github.com/Macjutsu/super/wiki/Days-Deadlines) option set for "2 days", the deadline would be active 2 days after zero day.

The default `super` behavior automatically sets the workflow zero date to the date (and time) when the workflow target is initially selected or a new Apple software update/upgrade becomes available.

## Schedule Deferred Start Days

Automatically defer the `super` workflow the specified number of days has passed since the workflow zero date.

__Command option example:__  
`--schedule-deferred-start-days=14`

__Command option disable example:__  
`--schedule-deferred-start-days=X`

__Configuration Profile Example:__  
`<key>ScheduleDeferredStartDays</key>`  
`<string>14</string>`

Similar to the built-in system [managed software update deferrals](https://support.apple.com/guide/deployment/install-and-enforce-software-updates-depd30715cbb) mechanism, this option prevents the `super` workflow from starting (or interrupting the user) until after the deferred start number of days has passed.

## Schedule Zero Date macOS Release

Set the workflow zero date to the release day of the target macOS update or upgrade. 

__Command option example:__  
`--schedule-zero-date-release`

__Command option disable example:__  
`--schedule-zero-date-release-off`

__Configuration Profile Example:__  
`<key>ScheduleZeroDateRelease</key>`  
`<true/>`

This option relies on the [Mac Admins Open Source SOFA](https://sofa.macadmins.io) macOS data feed. Specifically, if the workflow target is a macOS update or upgrade, then `super` downloads `https://sofafeed.macadmins.io/v1/macos_data_feed.json` to determine the specific macOS version release date. This date is used to set the workflow zero date.

When this option is enabled, if the `super` workflow target is not a macOS update or upgrade, then the default automatic workflow zero date is used. Similarly, if the SOFA data feed can't be reached or the target macOS version isn't found, then the default automatic workflow zero date is used.

## Schedule Zero Date Custom SOFA URL

Use a specific (presumably internal) custom SOFA URL for the macOS releases data feed.

__Command option example:__  
`--schedule-zero-date-sofa-custom-url=https://sofa.example.com/v1/macos_data_feed.json`

__Command option disable example:__  
`--schedule-zero-date-sofa-custom-url=X`

__Configuration Profile Example:__  
`<key>ScheduleZeroDateSOFACustomURL</key>`  
`<string>https://sofa.example.com/v1/macos_data_feed.json</string>`

This option requires that you have also specified the `--schedule-zero-date-release` option. Similarly, if the custom SOFA data feed can't be reached or the target macOS version isn't found, then the default automatic workflow zero date is used.

## Schedule Zero Date Manual Override

Set a specific workflow zero date and time.

__Command option example:__  
`--schedule-zero-date-manual=2024-10-02:10:15`

__Command option disable example:__  
`--schedule-zero-date-manual=X`

__Configuration Profile Example:__  
`<key>ScheduleZeroDateManual</key>`  
`<string>2024-10-02:10:15</string>`

At a minimum, you must always specify "YYYY-MM-DD". Hours are represented by a 24-hour clock, and any non-specified hours or minutes are rounded to "00".

This option is largely used for testing days-based workflows, but it can also be used in production to set potentially more consistent day zero behavior.
