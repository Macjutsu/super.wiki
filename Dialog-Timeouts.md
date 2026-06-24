As a default, `super` dialogs (that appear in the middle of the screen and are expecting a response from the user) will wait forever for a user to respond. Conversely, `super` notifications (that normally appear in the top right) are temporary and dismiss automatically.

Obviously, waiting indefinitely for a user that may never respond prevents the `super` workflow from continuing. Thus, there are several options for controlling dialog timeouts so the `super` workflow can continue or try again later.

When a dialog timeout expires, each dialog type has unique behavior, as detailed below. Also, if possible given other [display customization options](https://github.com/Macjutsu/super/wiki/Display-Customization), the countdown of the timeout is displayed in dialogs.

## Dialog Timeout Option Overrides

For all dialog timeout options, times less than 60 seconds or more than 86400 seconds (1 day) are rounded accordingly. Also, if any [days deadlines](https://github.com/Macjutsu/super/wiki/Days-Deadlines) or [date deadlines](https://github.com/Macjutsu/super/wiki/Date-Deadlines) are soon, then any dialog timeout option times above 120 seconds (2 minutes) are reduced to 120 seconds. Finally, note that the `--test-mode`(https://github.com/Macjutsu/super/wiki/Testing-and-Validation) option will temporarily override dialog timeouts.

## Default Dialog Timeout

Set an automatic timeout for all interactive dialogs in seconds.

__Command option example:__  
`--dialog-timeout-default=600`

__Command option disable example:__  
`--dialog-timeout-default=X`

__Configuration profile example:__  
`<key>DialogTimeoutDefault</key>`  
`<string>600</string>`

Again, using this option overrides the default interactive dialog behavior of never timing out. When a dialog timeout expires, each dialog type has unique behavior, as detailed below.

## User Authentication Dialog Timeout

On Mac computers with Apple Silicon, the number of seconds to wait for the user to successfully authenticate when presented with the user-authenticated dialog.

__Command option example:__  
`--dialog-timeout-user-auth=600`

__Command option disable example:__  
`--dialog-timeout-user-auth=X`

__Configuration profile example:__  
`<key>DialogTimeoutUserAuth</key>`  
`<string>600</string>`

Using this option overrides the user authentication dialog default behavior of never timing out or any timeout set via the `--dialog-timeout-default` option.

If the user doesn't authenticate the macOS update/upgrade within this timeout, then the `super` workflow exits and tries again later based on the [error deferral timer](https://github.com/Macjutsu/super/wiki/Deferral-Behavior).

If you are also using any other [display customization options](https://github.com/Macjutsu/super/wiki/Display-Customization), a limitation of IBM Notifier prevents the dialog timeout countdown from being displayed in the user authentication dialog. However, the timeout still expires in the specified time.

__The dialog timeout in a user authentication dialog__

![The dialog timeout in a user authentication dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Timeout-User-Authentication-Dialog.png)

## User Choice Dialog Timeout

Set an automatic timeout for the user choice (restart/install or defer) dialog in seconds.

__Command option example:__  
`--dialog-timeout-user-choice=600`

__Command option disable example:__  
`--dialog-timeout-user-choice=X`

__Configuration profile example:__  
`<key>DialogTimeoutUserChoice</key>`  
`<string>600</string>`

Using this option overrides the user choice dialog default behavior of never timing out or any timeout set via the `--dialog-timeout-default` option.

If the user choice dialog timeout expires, then the `super` workflow is automatically deferred. This also increments the counter of any `--deadline-count-soft` or `--deadline-count-hard` [count deadline options](https://github.com/Macjutsu/super/wiki/Count-Deadlines).

If you are also using the [`--deferral-timer-menu`](https://github.com/Macjutsu/super/wiki/Deferral-Behavior) option or any other [display customization options](https://github.com/Macjutsu/super/wiki/Display-Customization), a limitation of IBM Notifier prevents the dialog timeout countdown from being displayed in the restart or defer dialog. However, the timeout still expires in the specified time.

__The dialog timeout in a user choice dialog__

![The dialog timeout in a user choice dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Timeout-User-Choice-Dialog.png)

## User Scheduled Install User Choice Dialog Timeout

Set an automatic timeout for the scheduled install user choice dialog in seconds.

__Command option example:__  
`--dialog-timeout-user-schedule=600`

__Command option disable example:__  
`--dialog-timeout-user-schedule=X`

__Configuration profile example:__  
`<key>DialogTimeoutUserSchedule</key>`  
`<string>600</string>`

Using this option overrides the scheduled install user choice dialog default behavior of never timing out or any timeout set via the `--dialog-timeout-default` option.

If the user scheduled install dialog timeout expires, then the `super` workflow is automatically deferred. This also increments the counter of any `--deadline-count-soft` or `--deadline-count-hard` [count deadline options](https://github.com/Macjutsu/super/wiki/Count-Deadlines).

The countdown of the dialog timeout is always displayed in the scheduled install user choice dialog.

__The dialog timeout in a scheduled install user choice dialog__

![The dialog timeout in a scheduled install user choice dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Timeout-Scheduled-Install-User-Choice-Dialog.png)

## Soft Deadline Dialog Timeout

Set an automatic timeout for the soft deadline restart dialog in seconds.

__Command option example:__  
`--dialog-timeout-soft-deadline=600`

__Command option disable example:__  
`--dialog-timeout-soft-deadline=X`

__Configuration profile example:__  
`<key>DialogTimeoutSoftDeadline</key>`  
`<string>600</string>`

Using this option overrides the soft deadline dialog default behavior of never timing out or any timeout set via the `--dialog-timeout-default` option.

If the soft dialog timeout expires, then the "Restart" button is automatically selected. In other words, if you set either the `--dialog-timeout-soft-deadline` or the `--dialog-timeout-default` options along with any of the soft deadline options, then you are effectively setting the behavior to act as a hard deadline after the soft dialog timeout expires.

The countdown of the dialog timeout is always displayed in the soft deadline restart dialog.

__The dialog timeout in a soft deadline dialog__

![The dialog timeout in a soft deadline dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Timeout-Soft-Deadline-Dialog.png)

## Insufficient Storage Dialog Timeout

Set an automatic timeout for the [insufficient storage dialog](https://github.com/Macjutsu/super/wiki/Testing-and-Validation) in seconds.

__Command option example:__  
`--dialog-timeout-insufficient-storage=1800`

__Command option disable example:__  
`--dialog-timeout-insufficient-storage=X`

__Configuration profile example:__  
`<key>DialogTimeoutInsufficientStorage</key>`  
`<string>1800</string>`

Using this option overrides the insufficient storage dialog default behavior of never timing out or any timeout set via the `--dialog-timeout-default` option.

If the user is unable to reclaim enough free storage space available before the dialog timeout, then the workflow exits and tries again later based on the [error deferral timer](https://github.com/Macjutsu/super/wiki/Deferral-Behavior).

The countdown of the dialog timeout is always displayed in the insufficient storage dialog.

__The dialog timeout in an insufficient storage dialog__

![The dialog timeout in an insufficient storage dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Timeout-Insufficient-Storage-Dialog.png)

## Power Required Dialog Timeout

Set an automatic timeout for the [power required dialog](https://github.com/Macjutsu/super/wiki/Testing-and-Validation) in seconds.

__Command option example:__  
`--dialog-timeout-power-required=1800`

__Command option disable example:__  
`--dialog-timeout-power-required=X`

__Configuration profile example:__  
`<key>DialogTimeoutPowerRequired</key>  
<string>1800</string>`

Using this option overrides the power required dialog interactive dialog default behavior of never timing out or any timeout set via the `--dialog-timeout-default` option.

If the user is unable to attach the Mac to a power adapter before the timeout, then the workflow exits and tries again later based on the [error deferral timer](https://github.com/Macjutsu/super/wiki/Deferral-Behavior).

The countdown of the dialog timeout is always displayed in the power required dialog.

__The dialog timeout in a power required dialog__

![The dialog timeout in a power required dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Timeout-Power-Required-Dialog.png)

## Delete All Dialog Timeouts

Delete all locally set dialog timeouts, thus returning to the default behavior of not timing out for any interactive dialog.

__Command option example:__  
`--dialog-timeout-delete-all`

This option cannot be set via a MDM configuration profile. However, any other dialog timeout options that are specified via [a `super` MDM configuration profile](https://github.com/Macjutsu/super/wiki/Configure-and-Deploy#mdm-configuration-profile) remain in effect.
