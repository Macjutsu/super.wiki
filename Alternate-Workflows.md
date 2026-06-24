If there is no actively logged-in user (the system is at the login window), then the default `super` workflow automatically downloads and installs any macOS updates requiring a restart. Conversely, if a user is actively logged in and the `super` workflow has successfully downloaded an update that requires a restart, then the default behavior is to ask the user if they want to restart now or defer until later.

The options below offer alternate workflow behaviors that can be especially helpful when using `super` to deploy non-system updates or when used with [temporary `super` workflows](https://github.com/Macjutsu/super/wiki/Advanced-Alternate-Configurations).

## Require an Active User

Only allow the `super` workflow to continue if there is a currently logged-in user.

__Command option example:__  
`--workflow-require-active-user`

__Command option disable example:__  
`--workflow-require-active-user-off`

__Configuration profile example:__  
`<key>WorkflowRequireActiveUser</key>`  
`<true/>`

With this option enabled, if there is no active user when the `super` workflow runs, then an automatic error deferral will restart the workflow for later.

## Restart Without Updates

Make `super` perform a system restart even if there are no restart-required macOS updates or upgrades.

__Command option example:__  
`--workflow-restart-without-updates`

__Command option disable example:__  
`--workflow-restart-without-updates-off`

__Configuration profile example:__  
`<key>WorkflowRestartWithoutUpdates</key>`  
`<true/>`

__DO NOT USE this option if you want to perform macOS updates or upgrades. This option is literally designed for the case when you do not want to perform a macOS update but you still want to enforce a system restart.__

This option can also be used along with the [`--install-jamf-policy-triggers`](https://github.com/Macjutsu/super/wiki/Install-Jamf-Pro-Policies) and `--workflow-disable-update-check` options to specify a workflow that will only install Jamf Pro Policies and then forcibly restart the computer.

__The restart without updates dialog__

![The restart without updates dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Restart-Without-Updates-Dialog.png)

__The restart without updates notification__

![The restart without updates notification](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Restart-Without-Updates-Notifiction.png)

## Disable Software Update Check

Disable the `super` workflow from checking for, downloading, or installing any Apple software updates or upgrades, even if they are available.

__Command option example:__  
`--workflow-disable-update-check`

__Command option disable example:__  
`--workflow-disable-update-check-off`

__Configuration profile example:__  
`<key>WorkflowDisableUpdateCheck</key>`  
`<true/>`

__DO NOT USE this option if you want to perform macOS updates or upgrades. This option is literally designed for the case when you do not want to perform any Apple software updates.__

This option is most commonly used for a workflow where you only want to install the `super` items without actually starting a macOS update or upgrade workflow. This option can also be used along with the [`--install-jamf-policy-triggers`](https://github.com/Macjutsu/super/wiki/Install-Jamf-Pro-Policies) and/or `--workflow-restart-without-updates` options.

Obviously, the `--workflow-disable-update-check` option cannot be used along with the `--workflow-only-download` options.

Lastly, you can use the `--workflow-disable-update-check` option along with the [`--reset-super`](https://github.com/Macjutsu/super/wiki/Configure-and-Deploy) and [`--auth-delete-all`](https://github.com/Macjutsu/super/wiki/Apple-Silicon-Local-Credentials) options to fully disable any active or deferred `super` workflows. With this combination of options, all local `super` settings and credentials are deleted and any existing `super` processes are killed.

## Disable Automatic Relaunch

Disable the automatic relaunch of `super` after the current workflow successfully completes.

__Command option example:__  
`--workflow-disable-relaunch`

__Command option disable example:__  
`--workflow-disable-relaunch-off`

__Configuration profile example:__  
`<key>WorkflowDisableRelaunch</key>`  
`<true/>`

As a default, if the `super` workflow completes (for example, when macOS is already on the latest version that is available and/or allowed), `super` automatically relaunches every 360 minutes (6 hours) to check for the availability of new macOS software. Additionally, every time `super` starts up, it also checks for settings deployed via configuration profile.

While the `--workflow-disable-relaunch` option disables this behavior, you can also adjust the timing of the automatic relaunch via the [`--deferral-timer-workflow-relaunch`](https://github.com/Macjutsu/super/wiki/Deferral-Behavior) option.

## Reset `super` After Completion

Reset all local `super` settings after the current workflow successfully completes.

__Command option example:__  
`--workflow-reset-super-after-completion`

__Command option disable example:__  
`--workflow-reset-super-after-completion-off`

This option can only be enabled or deployed via command line. It's useful for specifying an alternate temporary `super` workflow that's only active until successful completion. For example, combining this option with the [`--install-macos-major-upgrades`](https://github.com/Macjutsu/super/wiki/Install-macOS-Updates-and-Upgrades) option allows `super` to perform a macOS major upgrade and then return to the default behavior of only targeting macOS minor updates.

Further, you can combine this option with the [`--workflow-install-now`](https://github.com/Macjutsu/super/wiki/User-Initiated-Workflows) option to allow for a temporary user-initiated mac OS upgrade workflow that, again, after completion will return `super` back to a default workflow.

Keep in mind that managed settings deployed via configuration profile always remain active and will override any command line options. As such, it's best to keep "always configured" `super` options deployed via configuration profiles and "temporary" `super` options deployed via command line.
