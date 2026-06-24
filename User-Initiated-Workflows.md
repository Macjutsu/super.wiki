First, it's important to understand that when there is no actively logged-in user, the `super` workflow automatically continues (to install and/or restart) without any user interaction. However, [the default `super` workflow when there is an actively logged-in user](https://github.com/Macjutsu/super/wiki/Deferral-Behavior) is not ideal if you want to immediately start installing and/or restarting. For example, if you prefer to have your `super` workflow initiated by the user using a management tool like [Jamf Pro's Self Service +](https://learn.jamf.com/r/en-US/self-service-plus-documentation/Jamf_Self_Service_Plus_for_macOS), then you need to enable additional `super` options for the best user experience.

Also, keep in mind, there are additional [alternate workflow options](https://github.com/Macjutsu/super/wiki/Alternate-Workflows) that can further adjust the `super` workflow behavior.

## Install Now

Start the `super` (install and/or restart) workflow immediately.

__Command option example:__  
`--workflow-install-now`

__Command option disable example:__  
`--workflow-install-now-off`

__Configuration profile example:__  
`<key>WorkflowInstallNow</key>`  
`<true/>`

Because the `super` install now workflow may have several things to do (like download a macOS update or upgrade) before the system can be restarted, additional notifications are shown to keep the user apprised of the workflow progress.

__`super` has no control over the amount of time the macOS update or upgrade takes__, but the notifications automatically update with more accurate estimates once certain milestones are reached. You can significantly reduce the user wait time by pre-downloading macOS updates or upgrades via the `--workflow-only-download` option.

__The install now starting notification__

![The install now starting notification](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Install-Now-Starting-Notifiction.png)

__The install now downloading notification__

![The install now downloading notification](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Install-Now-Downloading-Notifiction.png)

__The macOS update/upgrade restart notification__

![The macOS update/upgrade restart notification](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/macOS-Update-Upgrade-Restart-Notifiction.png)

__The install now completed notification__

![The install now completed notification](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Install-Now-Completed-Notifiction.png)

## Only Download

Download and prepare macOS updates or upgrades but do not start any installation workflow.

__Command option example:__  
`--workflow-only-download`

__Command option disable example:__  
`--workflow-only-download-off`

__Configuration profile example:__  
`<key>WorkflowOnlyDownload</key>`  
`<true/>`

This `super` option is designed to work along with the `--workflow-install-now` option to significantly reduce the wait time for user-initiated macOS update or upgrade workflows. However, it's important to note that this option does not set the [workflow schedule zero-day date](https://github.com/Macjutsu/super/wiki/Workflow-Schedule-Behavior).

For computers managed by [Jamf Pro](https://www.jamf.com/products/jamf-pro/), this workflow also automatically collects inventory after the macOS update or upgrade has been successfully downloaded. This feature can be used along with [a `super` downloaded status Jamf Pro inventory Extension Attribute script](https://github.com/Macjutsu/super/tree/main/Super-Friends/Jamf-Pro) to enable further automation.

For example, you can create a Jamf Pro Smart Group based on the `super` downloaded status. Use this group as the Scope for a Jamf Pro Self Service Policy that allows the user to start the `super --workflow-install-now` workflow. This results in a Self Service Policy that allows the user to install macOS updates or upgrades but only when they are fully prepared and ready for immediate restart.
