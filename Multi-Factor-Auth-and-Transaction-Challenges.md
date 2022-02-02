## Contents

* [UE Auth](https://github.com/UnitedEffects/ueauth/wiki)
* [Overview](https://github.com/UnitedEffects/ueauth/wiki/Overview)
* [Getting Started](https://github.com/UnitedEffects/ueauth/wiki/Getting-Started)
* [Local Setup](https://github.com/UnitedEffects/ueauth/wiki/Local-Setup)
* [Specifications](https://github.com/UnitedEffects/ueauth/wiki/Specifications)
* [System Configuration](https://github.com/UnitedEffects/ueauth/wiki/System-Configuration)
* [AuthGroup Configuration](https://github.com/UnitedEffects/ueauth/wiki/AuthGroup-Configuration)
* [Notification Plugin](https://github.com/UnitedEffects/ueauth/wiki/Notification-Plugin)
* [Permissions & Access Claims](https://github.com/UnitedEffects/ueauth/wiki/UE-Auth-Permissions)
* [MFA & Transaction Challenges](https://github.com/UnitedEffects/ueauth/wiki/Multi-Factor-Auth-and-Transaction-Challenges)
* [FAQ & Tips](https://github.com/UnitedEffects/ueauth/wiki/FAQ-and-Tips)

UE Auth uses the plugin system to enable MFA via transaction challenges. The code allows for multiple providers to be added over time as long as they respect the interface. Currently, there are two possible providers:

1. http-proxy: A generic proxy system that passes all request to an external service (not provided by United Effects) that manages the various elements of binding user devices to accounts, issuing device challenges, revoking devices, and providing installation and setup instructions.
2. [privakey](https://privakey.com): Privakey has partnered with United Effects to enable their solution as a provider. Their API has been adapted through the challenge interface and is available throughout UE Auth. [Privakey](https://privakey.com) as a provider allows each Auth Group to create their own privakey cloud account and configure UE Auth to use that account, enabling a more customized MFA experience per Auth Group platform instance. Additionally, Privakey allows for the possibility of each Auth Group to create their own branded version of the AuthWallet mobile app used, though this feature is not provided by the UE Auth repository in any way. You can read more about Privakey with the following links:
	* https://privakey.com
	* https://docs.privakey.com/reference
	* https://tech.privakey.com/cloudAdoption

This approach allows UE Auth to add additional provider options over time.

## Assumptions Before you Begin

* You are working with the UE Auth code and/or are interacting with the API
* You have Root Auth Group access to enable global settings if those settings are not enabled already
* If you do not have Root access but global settings are enabled, then you have admin permissions for your Auth Group to change those settings
* The instructions provided here are specific to the API and assume all interaction is through http requests. If you are attempting to enable MFA in the commercial product [UE Core provided by United Effects](https://unitedeffects.com), this guide may be helpful but does not provide any details regarding that user experience. Please [contact United Effects directly](mailto:team@unitedeffects.com) for instructions. 

## Getting Started

In order to utilize MFA the following high level steps must be taken. This guide will walk through each of the subsequent sections:

1. **Notifications**: The MFA plugin requires that the notifications plugin be enabled and active globally
2. **Global Setup**: Enable the global MFA plugin and select which provider(s) the Auth Groups will be able to utilize
3. **Auth Group Setup**: Ensure the notifications are enabled and then enable the mfaChallenge option on an Auth Group. Choose whether or not Auth Group Accounts must use MFA or have an option to opt-in

### Notifications

You can read about how the notifications plugin works and how to enable it here: [Notification Plugin](https://github.com/UnitedEffects/ueauth/wiki/Notification-Plugin)
 
### Global Setup

tbd....


### Auth Group Setup

tbd...

## User Enablement and Flows

Depending on whether or not the Auth Group is forcing MFA, users can either opt-in or be forced through setup on their next login.

### Opt-In

tbd...

### Enforced

tbd...

### Recovery

tbd...


## Contributing a Provider

You may want to contribute a new provider through a Pull Request. Here is where in the code you can find the various providers.

(PICTURE OF CODE)

### The Challenge Interface

tbd...
