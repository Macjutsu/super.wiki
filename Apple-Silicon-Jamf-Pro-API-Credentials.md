__Even with root privileges, 'super' cannot enforce software updates on Mac computers with Apple silicon without additional update credentials. Mac computers with Intel do not require additional software update credentials.__

For Mac computers with Apple silicon on macOS 11.5 or later, `super` supports a MDM push software update enforcement workflow via [Jamf Pro API](https://developer.jamf.com/jamf-pro/docs/jamf-pro-api-overview) credentials. On older systems, the Jamf Pro API credentials are still validated and saved, but the MDM push software update workflow is not attempted until the system is at least macOS 11.5.

Alternately, for Mac computers with Apple silicon, `super` also supports more reliable and performant workflows that update via [local update credentials](https://github.com/Macjutsu/super/wiki/Apple-Silicon-Local-Credentials).

__Only one Apple silicon authentication method is allowed at a time. If you specify multiple authentication methods, then only one will be saved via the priority order as follows: local end user's password, then an existing local account, then the local "super" service account, Jamf Pro API client/secret credentials, and finally Jamf Pro API username/password credentials.__

## Required Jamf Identifiers via MDM Configuration Profile

In order to send a managed software update request via the Jamf Pro API, `super` must know the computer's Jamf Computer ID __and on Jamf Pro 11.28+ the computer's Jamf Management ID__. Although the `super` workflow can automatically resolve the computer's Jamf Computer ID via the `jamf recon` command, there is no method to automatically resolve the computer's Jamf Management ID.

__Therefore, in order for the `super` workflow to send managed software update requests using Jamf Pro 11.28+, you are required to deploy the following two settings via [a `super` MDM configuration profile](https://github.com/Macjutsu/super/wiki/Configure-and-Deploy#mdm-configuration-profile).__

__Configuration profile example:__  
`<key>AuthJamfComputerID</key>`  
`<string>$JSSID</string>`  
`<key>AuthJamfManagementID</key>`  
`<string>$MANAGEMENTID</string>`

## Authenticate MDM via Jamf Pro API

Jamf Pro 10.49 introduced support for authentication via [API roles and client credentials](https://learn.jamf.com/r/en-US/jamf-pro-documentation-current/API_Roles_and_Clients). However, at this point all versions of Jamf Pro still support API authentication via [user account and password credentials](https://learn.jamf.com/r/en-US/jamf-pro-documentation-current/Jamf_Pro_User_Accounts_and_Groups). Although `super` still supports both methods, the newer API roles and clients method is more secure, and as such is considered the best practice.

These credentials cannot be set via a MDM configuration profile as doing so would make them visible to any macOS user in System Settings (or System Preferences). These credentials are encoded in base64 format and then stored in the System keychain. Although these credentials are not stored in "clear text", any local administrator can access the base64 encoded strings in the System keychain.

### Jamf Pro 10.49+ API Roles and Clients Authentication

A Jamf Pro [API client ID and client secret](https://learn.jamf.com/r/en-US/jamf-pro-documentation-current/API_Roles_and_Clients) with appropriate privileges to request macOS managed software update MDM commands.

__Command option example:__  
`--auth-jamf-client=688326af-6be1-4fd4-868a-e33a167b01e6`  
`--auth-jamf-secret=f56df3be3f73e3694b6a19ffd0e59cbf28e20b4acb1a6868e6d73170120d955e`

Jamf Pro API client ID and client secret values do not contain any special characters, thus do not require any special handling in the command line.

### Jamf Pro User Account and Password Authentication

A Jamf Pro [user account name and password](https://learn.jamf.com/r/en-US/jamf-pro-documentation-current/Jamf_Pro_User_Accounts_and_Groups) with appropriate privileges to request macOS managed software update MDM commands.

__Command option example:__  
`--auth-jamf-account='superapi'`  
`--auth-jamf-password='ThisIs@Test'`

When deploying `super` using the command line, if either the account name or password contains any special characters or spaces, then you should surround the text with single `'` quotes. However, when deploying `super` using a [Jamf Pro Policy with Script Parameters](https://github.com/Macjutsu/super/wiki/Jamf-Pro-Deployment#jamf-pro-policy), do not use single quotes.

__Jamf Pro Policy Script Parameters example:__  
`--auth-jamf-account=superapi`  
`--auth-jamf-password=ThisIs@Test`

## Jamf Pro API Required Privileges

In addition to specifying a Jamf Pro API authentication option, you must also set appropriate Jamf Pro privileges to allow the saved credentials to start the MDM managed update workflow.

Starting with Jamf Pro 10.48, you have the option to enable [the "new" managed software updates feature](https://learn.jamf.com/r/en-US/jamf-pro-documentation-current/Updating_macOS_Using_Managed_Software_Updates). In addition to providing an updated Jamf Pro interface for managed macOS updates, this feature also introduced a new Jamf Pro API endpoint. Although `super` can automatically detect if you have this feature enabled in Jamf Pro, it requires dramatically different API permissions than the legacy API endpoint.

### Jamf Pro 10.48+ New Managed Software Updates Privileges

As covered previously on this page, Jamf Pro supports two different API authentication mechanisms, as such, the names of the required privileges are slightly different between the two mechanisms.

__New managed software updates privileges when authenticating via API roles and clients:__

* Create Managed Software Updates
* Read Computers
* Read Managed Updates
* Read Mobile Devices
* Send Computer Remote Command to Download and Install OS X Update
* Send Mobile Device Remote Command to Download and Install iOS Update
* View MDM command information in Jamf Pro API __(Jamf Pro 11.28+)__

![New managed software updates privileges](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Jamf-Pro-New-Privileges.png)

__New managed software updates privileges when authenticating via account and password:__

* Jamf Pro Server Objects > Computers > Read
* Jamf Pro Server Objects > Managed Software Updates > Create & Read
* Jamf Pro Server Objects > Mobile Devices > Read
* Jamf Pro Server Actions > Send Computer Remote Command to Download and Install macOS Update
* Jamf Pro Server Actions > Send Mobile Device Remote Command to Download and Install iOS Update
* Jamf Pro Server Actions > View MDM command information in Jamf Pro API __(Jamf Pro 11.28+)__

### Jamf Pro Legacy Managed Software Updates Privileges

As covered previously on this page, Jamf Pro supports two different API authentication mechanisms, as such the names of the required privileges are slightly different between the two mechanisms.

__Legacy managed software updates privileges when authenticating via API roles and clients:__

* Create Computers
* Create Managed Software Updates
* Read Managed Software Updates
* Send Computer Remote Command to Download and Install OS X Update
* Update Managed Software Updates
* View MDM command information in Jamf Pro API __(Jamf Pro 11.28+)__

![Legacy managed software updates privileges](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/Jamf-Pro-Legacy-Privileges.png)

__Legacy managed software updates privileges when authenticating via account and password:__

* Jamf Pro Server Objects > Computers > Create
* Jamf Pro Server Objects > Managed Software Updates > Create, Read, Update __(Jamf Pro 10.47+)__
* Jamf Pro Server Actions > Send Computer Remote Command to Download and Install macOS Update
* Jamf Pro Server Actions > View MDM command information in Jamf Pro API __(Jamf Pro 11.28+)__

## Custom Jamf Pro API URL

Set a specific custom Jamf Pro URL for API calls.

__Command option example:__  
`--auth-jamf-custom-url=https://jamf-api.domain.com`

__Command option disable example:__  
`--auth-jamf-custom-url=X`

__Configuration profile example:__  
`<key>AuthJamfCustomURL</key>`  
`<string>https://jamf-api.domain.com</string>`

The default behavior for `super` is to automatically discover the Jamf Pro management URL via the local Jamf Pro property list. However, setting this option overrides automatic URL discovery in favor of the specified URL.

## User Authentication MDM Failover

The unfortunate truth is that the MDM update workflow is too complicated to be reliable. If the MDM workflow fails, the default behavior of `super` is to automatically try again later based on the [error deferral timer](https://github.com/Macjutsu/super/wiki/Deferral-Behavior).

Alternately, the user authentication MDM failover option allows the currently logged-in user to provide local authentication so the update workflow can continue even if the MDM workflow fails.

__Command option example:__  
`--auth-mdm-failover-to-user=ALWAYS,DIALOG,DEADLINE,SCHEDULED,INSTALLNOW,ERROR`

__Command option disable example:__  
`--auth-mdm-failover-to-user=X`

__Configuration profile example:__  
`<key>AuthMDMFailoverToUser</key>`  
`<string>ALWAYS,DIALOG,DEADLINE,SCHEDULED,INSTALLNOW,ERROR</string>`

__The user authentication dialog__

![The user authentication dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/5.1.x/User-Authentication-Dialog.png)

### User Authentication MDM Failover Types

The user authentication MDM failover option allows you to choose from the following six types. Importantly, more than one type may be specified as long as they are separated by commas with no spaces:

- Fail over any time the MDM workflow fails (this encompasses all of the other types): `ALWAYS`

- Fail over any time the MDM workflow fails after a user choice dialog: `DIALOG`

- Fail over any time the MDM workflow fails if the workflow has passed a deadline: `DEADLINE`

- Fail over any time the MDM workflow fails for scheduled install workflows: `SCHEDULED`

- Fail over any time the MDM workflow fails for install now workflows: `INSTALLNOW`

- Fail over any time the MDM workflow fails if there is any other workflow error: `ERROR`

### Bootstrap Token Validation and Re-Escrow

In order to enforce macOS updates via MDM, the [computer's bootstrap token must be escrowed with your MDM service](https://support.apple.com/guide/deployment/use-secure-and-bootstrap-tokens-dep24dbdcf9e). Even if you don't enable the user authentication MDM failover option, `super` always checks if the computer's bootstrap token was previously escrowed with the MDM service. However, just because the computer's bootstrap token was previously escrowed does not guarantee it's still valid. As such, on systems with macOS 13.3 or newer, `super` can also check the validity of the previously escrowed bootstrap token with the MDM service (assuming it can be reached).

If `super` detects an issue with the computer's bootstrap token escrow, and you have specified either the `ALWAYS` or `BOOTSTRAP` user authentication MDM failover types, then `super` attempts to re-escrow the computer's bootstrap token with the MDM service. However, the re-escrow attempt is only possible if the following criteria are met: the user successfully authenticates, the user account is a local admin, the user account has a [secure token](https://support.apple.com/guide/deployment/use-secure-and-bootstrap-tokens-dep24dbdcf9e), and the MDM service is available.

## Delete All Saved Credentials

Delete all previously saved Apple silicon update credentials.

__Command option example:__  
`--auth-delete-all`

This includes deleting any saved account credentials and any automatically generated local "super" service account. This option cannot be set via a MDM configuration profile.
