Troubleshooting any `super` workflow starts with inspecting command line output or log files.

## Understanding the Main super.log

The `super` workflow generates a variety of log files, but you should always start with the main `super` workflow log. This log is located at __/Library/Management/super/logs/super.log__. When run from the command line, `super` also outputs the content of the super.log in real time.

__Not only is this the main `super` workflow log, it's the only log that is designed to be easily human-readable. As such, it should be the first thing you look at when troubleshooting workflow issues.__

__super.log line entry example:__  
`
Tue Oct 10 06:58:29 ASVM-13-0 super[4450]: Status: A macOS minor update is available: macOS Ventura 13.6-22G120
`

As you can see from this super.log example, the beginning of the log line entry contains the date, time, computer hostname, process name, and process ID.

### Search and Filter With the Console Application

While the super.log can appear daunting, you can easily narrow your troubleshooting scope by searching for the phrases "warning" or "error" in the super.log. The built-in macOS Console.app is not only the default application for the .log file type, it also has great text search and filter functionality.

__Filtering for errors with Console__

![Filtering for errors with Console](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Troubleshooting-Console.png)

### Limited Installation Logging

When `super` is initially installed (via any method) or deployed via [Jamf Pro](https://www.jamf.com/products/jamf-pro/) only the initial installation and startup super.log entries are returned to the install process or Jamf Pro Policy log. This is by design, so as not to hang the install process or Jamf Pro agent while the rest of the `super` update workflow (which may take a very long time) continues.

However, the super.log is always updated as long as the `super` workflow is active. Simply open the super.log in any other appropriate application (like Console.app) to view the full `super` workflow history.

### Log Archives

Anytime a `super` log file grows to be more than 1 MB in size, all the current `super` logs are archived and new "empty" logs are started. Older `super` logs can be found in .zip archives in the __/Library/Management/super/logs-archive/__ folder. You may also find an archive of logs for older versions of `super` (with a file name containing "legacy"). The `super` workflow never deletes any log file or log archive.

## Display Configuration Status

Show the current status of a wide variety of system and `super` related items.

__Command option examples:__  
`sudo super --config-status`

While this option does require root permissions, it does not start or interrupt any `super` workflow. The output from this option is ideal for troubleshooting configuration issues without having to interrogate any `super` log files. Further, the output from this option does not contain any saved credential details, so it's ideal for sharing with others to assist in your troubleshooting efforts.

Configuration status shown by this option includes:

- macOS system and `super` versions
- Current `softwareupdate` cache status
- Current `super` workflow status
- File listings of the contents of the `super` folder
- Contents of all `super` settings files (without saved credential details)
- Complete history of all macOS minor updates and major upgrades
- Complete history of all macOS security updates

## Open Logs in Console

If you are logged into macOS, this option automatically opens all available `super` generated logs in the Console.app. This option cannot be set via a MDM configuration profile.

__Command option examples:__  
`--open-logs` or `-o` or `-O`

## Use Verbose Mode

Generate additional debugging output to the command line and various `super` logs.

__Command option examples:__  
`--verbose-mode` or `-V`

__Command option disable examples:__  
`--verbose-mode-off` or `-v`

__Configuration profile example:__  
`<key>VerboseMode</key>`  
`<true/>`

__super.log verbose mode line entry example:__  
`
Tue Oct 10 06:57:23 ASVM-13-0 super[3316]: Verbose Mode: Function check_current_user: current_user_is_admin is: TRUE
`

Even in verbose mode, the super.log remains the primary source of `super` workflow information. As you can see from this verbose mode super.log example, in addition to the standard log line information, the phrase "Verbose Mode" appears as does the specific `super` script function name that was running at the time. Knowing the specific script function can significantly help finding the source of any potential issues within the `super` script.

Useful information in the verbose mode super.log includes: the values of internal `super` script parameters, the contents of the `super` preference file /Library/Management/super/com.macjutsu.super.plist, and the output of other helper commands or processes used in the `super` workflow.

Further, when `super` is run with the `--verbose-mode` option, updated credential passwords are also displayed in the command line but are not saved to the super.log file on disk. This obviously helps identify password-related issues.

**Avoid widespread deployment of the `--verbose-mode` option in a production environment as it creates very large log files. This mode is designed specifically for troubleshooting isolated issues and should be used sparingly.**

## Reset Local Settings

Delete locally saved configuration in the main `super` settings file and delete workflow caches.

__Command option examples:__  
`--reset-super` or `-x` or `-X`

Sometimes the main `super` settings file may contain previously configured options and workflow caches that are causing unexpected results, so resetting this can help resolve issues. This option cannot be set via a MDM configuration profile. However, any other options that are specified via [a `super` MDM configuration profile](https://github.com/Macjutsu/super/wiki/Configure-and-Deploy#mdm-configuration-profile) remain in effect as long as the `super` workflow remains active.

__This option does not delete any [local credential options](https://github.com/Macjutsu/super/wiki/Apple-Silicon-Local-Credentials), [Jamf Pro API credential options](https://github.com/Macjutsu/super/wiki/Apple-Silicon-Jamf-Pro-API-Credentials), or [advanced alternate configurations](https://github.com/Macjutsu/super/wiki/Advanced-Alternate-Configurations).__ However, you can also use this option along with the `--auth-delete-all` option to also delete any saved [local credential options](https://github.com/Macjutsu/super/wiki/Apple-Silicon-Local-Credentials) or [Jamf Pro API credential options](https://github.com/Macjutsu/super/wiki/Apple-Silicon-Jamf-Pro-API-Credentials). Additionally, you can use the [--config-delete-all](https://github.com/Macjutsu/super/wiki/Advanced-Alternate-Configurations) option to disable and delete any advanced alternate configurations.

## Installation Troubleshooting

You can easily reinstall or update `super` by simply running a copy of the `super` script from outside its working folder __/Library/Management/super/__, or if deploying via Jamf Pro Policy, running a Policy that contains the `super` script again. However, reinstalling `super` almost never solves any workflow problems. The only issues resolved by reinstalling are those that are either fixed by a new version of `super` or issues as a result of improper manual installation.

In other words, avoid deploying or installing `super` itself directly into the working folder. Instead, it's best to rely on the automatic installation mechanism that `super` provides for you.

### Pre-Installing Helpers

All `super` dialogs and notifications are handled by [IBM Notifier.app](https://github.com/IBM/mac-ibm-notifications) and macOS upgrade workflows leverage [`mist-cli`](https://github.com/ninxsoft/mist-cli). Normally, if either of these items are not found on the local system, they are automatically installed by `super` via direct download from GitHub.

If you have network issues preventing access to these GitHub repositories, then you can pre-install these items prior to running `super`. As long as IBM Notifier.app and `mist-cli` are in the expected location and are the correct version, then `super` does not attempt to automatically install them.

The original `mist-cli` package needs no modifications for a `super` compatible deployment. However, the IBM Notifier source provides no installer package, thus there is no default installation location and you would need to build your own installer. The `super` workflow expects the IBM Notifier.app to be located inside the default `super` working folder located at __/Library/Management/super/__.

### Uninstall `super`

Similar to reinstalling `super`, uninstalling and then installing `super` again is unlikely to resolve any workflow issues.

However, if you need to remove `super` from a computer, the [Super-Friends folder contains a `Remove-Super.sh` script](https://github.com/Macjutsu/super/blob/main/Super-Friends/Remove-super.sh) that deletes all `super`-related items.

## Understanding the super-audit.log

The super-audit.log (located at __/Library/Management/super/logs/super-audit.log__) is a significantly condensed version of the default super.log that only contains the most important status changes. Entries in the super-audit.log are limited to items considered necessary for most change management policies.

Items in the super-audit.log include:
- Initial `super` installation events
- Changes to workflow targets
- Changes to workflow zero date
- Changes to workflow deadlines
- Successful workflow completions
- Other events that dramatically alter the `super` workflow behavior.

## Understanding the super-metrics.log

The super-metrics.log (located at __/Library/Management/super/logs/super-metrics.log__) keeps track of the elapsed time between `super` workflow events. Essentially, the data in this log allows you to investigate how long it takes to complete `super` workflows, including all the user-facing events (interactive dialogs and notifications) within those workflows. For example, in the super-metrics.log, you can see how often a user has been presented with the user choice dialog (to restart/install or defer) and how long that user interaction takes to complete.

Items in the super-metrics.log include:
- Total workflow elapsed time from new target selection to final completion
- Elapsed time from workflow start to the opening of any dialog or notification
- Elapsed time while user is __active__ when a dialog or notification is open
- Elapsed time while user is __inactive__ when a dialog or notification is open
- Total elapsed time when a dialog or notification is open

## Understanding Sub-Process Logs

Other logs you might find in the `super` log folder __/Library/Management/super/logs/__ are not directly generated by `super` but are instead created by sub-processes that `super` leverages to accomplish the macOS update workflow. __Herin lies a fundamental truth about `super`, it's only a fancy script that is requesting other built-in macOS processes to do the actual work of updating macOS (because only the built-in processes are allowed to update macOS).__

The `super` workflow "watches" these logs to determine status. For example, if you know that a new macOS update should be available but the super.log states that there are no available updates, it's because output from the native macOS `mdmclient` and `softwarupdate` commands claimed that there were no available updates. In this case, `super` can't "make the system find the update better" as macOS systems are beholden to what `softwareupdate` thinks is "true" about the macOS update status. This is why for many error conditions, `super` is relegated to simply trying again later.

### mdmclient-list.log

Results of the last `/usr/libexec/mdmclient AvailableOSUpdates` command which generates structured JSON and XML text of all available Apple software updates including full macOS installers and security updates that are not otherwise exposed via the `softwareupdate` command.
 If the `mdmclient` results show that a software update or upgrade is deferred, and `super` detects that the system has [managed software update deferrals](https://support.apple.com/guide/deployment/install-and-enforce-software-updates-depd30715cbb), then the update or upgrade is not targeted. In other words, if the `mdmclient` reports that a software update or upgrade is deferred, then `super` respects that deferral and does not target that item.

This log file does not maintain a history, as it only shows the most recent list of available Apple software updates.

For advanced debugging and testing from the command line, you can force `super` to use a previously created static mdmclient-list.log instead of creating a new one. This can be accomplished by manually modifying the `super` script directly to specify a file path to an existing mdmclient-list.log using the `MDMCLIENT_LIST_DEBUG_LOG` parameter.

### msu-list.log

Results of the last `softwareupdate --list` command which should show the list of all available Apple software updates. This log is only generated if the results of the mdm-client.list indicate there is an available macOS update or upgrade. Further, systems with macOS 12.3 or newer also show any available macOS upgrades here.

This log file does not maintain a history, as it only shows the most recent list of available Apple software updates.

For advanced debugging and testing from the command line, you can force `super` to use a previously created static msu-list.log instead of creating a new one. This can be accomplished by manually modifying the `super` script directly to specify a file path to an existing msu-list.log using the `MSU_LIST_DEBUG_LOG` parameter.

### macos-installers-list.log

Results of the last `mist-cli` command, which should show the list of all available macOS upgrade installers. This log is only generated if [macOS minor update or major upgrade workflow options](https://github.com/Macjutsu/super/wiki/Install-macOS-Updates-and-Upgrades) require targeting a full macOS installer.

This log file does not maintain a history, as it only shows the most recent list of available full macOS installers.

For advanced debugging and testing from the command line, you can force `super` to use a previously created static macos-installers-list.log instead of creating a new one. This can be accomplished by manually modifying the `super` script directly to specify a file path to an existing macos-installers-list.log using the `MACOS_INSTALLERS_LIST_DEBUG_LOG` parameter.

### sofa-macos-data-feed.json

Results of the last download of the [Mac Admins SOFA macOS structured JSON feed](https://sofa.macadmins.io). This is used to determine macOS release dates when the [`--schedule-zero-date-release`](https://github.com/Macjutsu/super/wiki/Workflow-Schedule-Behavior) option is enabled and the workflow target is macOS update or upgrade.

This log file does not maintain a history, as it only shows the most recent SOFA macOS structured JSON feed.

### msu-workflow.log

A history of the results of all "non-list" `softwareupdate` commands.

The results of a variety of local `softwareupdate` workflow tasks can be found in this log, including:
- The download and installation of all non-macOS Apple software updates.
- The download and preparation of macOS updates (including RSR updates) if there is an active user logged in.
- When not using the MDM workflow, the installation of all macOS updates (including RSR updates).
- When not using the MDM workflow, and on macOS 12.3 and newer, the download, preparation, and installation of macOS upgrades.

### installer-workflow.log

A history of the results of all "non-list" `mist-cli` commands and all `startosinstall` commands.

The results of any macOS installer-based workflow tasks can be found in this log, including:
- The download and preparation of macOS installer applications via `mist-cli`.
- When not using the MDM workflow, on systems with macOS 12.2 and older, the preparation and installation of macOS upgrades.

### mdm-command.log

When using the MDM workflow, this log is generated by the macOS `log` command stream mechanism and filtered to show the MDM command progress. In other words, this log shows the exact dates and times when any MDM command is received by the system.

Interesting events in the mdm.log include:
- Received MDM command to check for updates:  
`Received HTTP response (200) [Acknowledged(ScheduleOSUpdateScan)`

- Received MDM command to return the list of available updates:  
`Received HTTP response (200) [Acknowledged(AvailableOSUpdates)`

- Received MDM blank push:  
`Received HTTP response (200) [Idle]`

- Received MDM command to start the download or install process:  
`Received HTTP response (200) [Acknowledged(ScheduleOSUpdate)`

### mdm-workflow.log

When using the MDM workflow, this log is generated by the macOS `log` command stream mechanism and filtered to show the `softwareupdated` reported progress. In other words, this log shows the local progress of the macOS update or upgrade process after the MDM command has been successfully received.

Interesting events in the mdmWorkflow.log include:
- The macOS update has started downloading:  
`(start): phase:DOWNLOADING_UPDATE`

- The macOS update is being validated and prepared:  
`(start): phase:PREPARING_UPDATE`

- The previous download or preparation phase is complete:  
`(end): phase:COMPLETED`

- The macOS update is complete and restart is imminent:  
`(start): phase:APPLYING`

## Adjusting Workflow Timeouts

In addition to the [display timeout options](https://github.com/Macjutsu/super/wiki/Display-Behavior) and the [testing and validation timeout options](https://github.com/Macjutsu/super/wiki/Testing-and-Validation), there are internal workflow error timeouts that can be manually adjusted in the `super` script itself.

The `super` workflow leverages a variety of timeouts in order to detect and handle workflow failures. For example, `super` "watches" the output of the `softwareupdate` command-line tool (via the msu-workflow.log) while it performs a macOS update task. If `softwareupdate` stops responding after a certain timeout, it's assumed that `softwareupdate` has hung or crashed and that the `super` workflow should try again later.

The original values for these timeouts are set based on significant testing, but it's simply impossible to predict how long a workflow should take on every possible system and network combination. In some cases, these values can be too aggressive given the performance of your local system and network speed.

It's important to understand that while you can adjust these workflow timeouts, the timeouts themselves do not directly affect the success of any sub-process. These timeouts only adjust the amount of time `super` is waiting for a sub-process or the system to return results. If the underlying mechanism that `super` is waiting for has crashed or hung, increasing these timeouts simply increases the amount of time it takes for `super` to detect the issue.

Workflow timeouts that can be manually adjusted in the `super` script include:
- The number of seconds to timeout various workflow startup processes if no progress is reported:  
`TIMEOUT_START_SECONDS=120`

- The number of seconds to timeout the `softwareupdate` macOS download/prepare workflow if no progress is reported:  
`TIMEOUT_MSU_SYSTEM_SECONDS=1200`

- The number of seconds to timeout the `softwareupdate` non-system update workflow if no progress is reported:  
`TIMEOUT_NON_SYSTEM_MSU_SECONDS=600`

- The number of seconds to timeout the `mist-cli` macOS installer download workflow if no progress is reported:  
`TIMEOUT_INSTALLER_DOWNLOAD_SECONDS=300`

- The number of seconds to timeout the macOS installation workflow if no progress is reported:  
`TIMEOUT_INSTALLER_WORKFLOW_SECONDS=600`

- The number of seconds to timeout MDM commands if no response is reported:  
`TIMEOUT_MDM_COMMAND_SECONDS=300`

- The number of seconds to timeout the MDM download/prepare workflow if no progress is reported:  
`TIMEOUT_MDM_WORKFLOW_SECONDS=600`
