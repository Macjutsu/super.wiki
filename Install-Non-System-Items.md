In addition to installing [macOS updates and upgrades](https://support.apple.com/guide/deployment/about-software-updates-depc4c80847a), `super` can also install non-system items. In fact, `super` automatically installs available non-system Apple software updates during a restart validation workflow that runs immediately after the system restarts from a macOS update or upgrade. Alternately, `super` can be configured to install non-system items without restarting or as a standalone workflow.

Also keep in mind, there are additional [alternate workflow options](https://github.com/Macjutsu/super/wiki/Alternate-Workflows) that can further adjust the `super` workflow behavior.

## Install Non-System Apple Software Updates Without Restarting

If there is no pending restart-required macOS update or upgrade, have `super` attempt to install non-system Apple software updates as soon as they become available.

__Command option example:__  
`--install-non-system-updates-without-restarting`

__Command option disable example:__  
`--install-non-system-updates-without-restarting-off`

__Configuration profile example:__  
`<key>InstallNonSystemUpdatesWithoutRestarting</key>`  
`<true/>`

Due to limitations in the macOS `softwareupdate` command, attempting to simultaneously install non-system Apple software updates (like Safari or Xcode Command Line Tools) at the same time as a macOS update or upgrade is unreliable. As such, the default `super` workflow prioritizes macOS updates and upgrades by installing them first. Then immediately after restarting from a macOS update or upgrade, the `super` restart validation workflow installs any available non-system Apple software updates.

Enabling the `--install-non-system-updates-without-restarting` option allows `super` to install any non-system Apple software updates that become available between macOS releases. If there is no active user when this workflow runs, then non-system Apple software updates are immediately downloaded and installed. However, if there is an active user, then an update dialog is presented to the user. The non-system Apple software update dialog is similar to the standard macOS update or upgrade dialog except that the user is prompted to simply "Install" rather than "Restart".

__The non-system Apple software updates dialog__

![The non-system Apple software updates dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Install-Non-System-Updates-Dialog.png)

__The non-system Apple software updates notification__

![The non-system Apple software updates notification](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Install-Non-System-Updates-Notification.png)

## Install Safari Updates Without Restarting

If there is no pending restart-required macOS update or upgrade, have `super` attempt to install Safari updates (but not other non-system Apple updates) as soon as they become available.

__Command option example:__  
`--install-safari-updates-without-restarting`

__Command option disable example:__  
`--install-safari-updates-without-restarting`

__Configuration profile example:__  
`<key>InstallSafariUpdatesWithoutRestarting</key>`  
`<true/>`

Due to limitations in the macOS `softwareupdate` command, attempting to simultaneously install non-system Apple software updates (like Safari or Xcode Command Line Tools) at the same time as a macOS update or upgrade is unreliable. As such, the default `super` workflow prioritizes macOS updates and upgrades by installing them first. Then immediately after restarting from a macOS update or upgrade, the `super` restart validation workflow installs any available non-system Apple software updates.

Enabling the `--install-safari-updates-without-restarting` option allows `super` to install any Safari updates that become available between macOS releases. If Safari is not actively running, then Safari updates are immediately downloaded and installed. However, if Safari is active, then an update dialog is presented to the user. The Safari update dialog is similar to the standard macOS update or upgrade dialog except that the user is prompted to simply "Install" rather than "Restart".

__The Safari updates dialog__

![The Safari updates dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Install-Safari-Updates-Dialog.png)

__The Safari updates notification__

![The Safari updates notification](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Install-Safari-Updates-Notification.png)

## Install Prioritize Non-Restart Updates

This option works with either the `--install-safari-update-without-restarting` or the `--install-non-system-updates-without-restarting` option to prioritize non-system updates before any other potential workflows.

__Command option example:__  
`--install-prioritize-non-restart-updates`

__Command option disable example:__  
`--install-prioritize-non-restart-updates-off`

__Configuration profile example:__  
`<key>InstallPrioritizeNonRestartUpdates</key>`  
`<true/>`

With this option enabled, even if a macOS update or upgrade is possible, this option forces the `super` workflow to target non-system updates for installation first. After the appropriate non-system items are installed, then the next time (based on the relaunch deferral timer) the `super` workflow runs, it reverts to the default targeting behavior (likely a pending macOS update/upgrade).
