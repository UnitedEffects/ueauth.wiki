## Contents

* [UE Auth](https://github.com/UnitedEffects/ueauth/wiki)
* [Overview](https://github.com/UnitedEffects/ueauth/wiki/Overview)
* [Getting Started](https://github.com/UnitedEffects/ueauth/wiki/Getting-Started)
* [Local Setup](https://github.com/UnitedEffects/ueauth/wiki/Local-Setup)
* [Specifications](https://github.com/UnitedEffects/ueauth/wiki/Specifications)
* [System Configuration](https://github.com/UnitedEffects/ueauth/wiki/System-Configuration)
* [AuthGroup Configuration](https://github.com/UnitedEffects/ueauth/wiki/AuthGroup-Configuration)
* [Notification Plugin](https://github.com/UnitedEffects/ueauth/wiki/Notification-Plugin)
* [MFA & Transaction Challenges](https://github.com/UnitedEffects/ueauth/wiki/Multi-Factor-Auth-and-Transaction-Challenges)
* [Federated SSO](https://github.com/UnitedEffects/ueauth/wiki/Federated-SSO)
* [Permissions & Access Claims](https://github.com/UnitedEffects/ueauth/wiki/UE-Auth-Permissions)
* [FAQ & Tips](https://github.com/UnitedEffects/ueauth/wiki/FAQ-and-Tips)

# OIDC Specification

We will eventually include a detailed overview of the OIDC specification as it applies to our implementation; however, there are a number of available documented overviews which apply and can be used in the interim. The core OIDC provider library we are using is actually an open source project which has done a good job of documenting the specifics of the OIDC implementation coded there. We have abstracted most of this functionality into our AuthGroup configuration via REST; however, if you are interested you can review [here](https://github.com/panva/node-oidc-provider/blob/main/docs/README.md). Additionally, the OIDC specification itself, including links and common client interface approaches can be found here: https://openid.net/developers/specs/

If you need help or have questions, please feel free to create an issue (recommended), message us, or send an email to [United Effects](mailto:team@unitedeffects.com)

# GET and PATCH

We use oData for GET endpoints and the JSON Patch specification for Patch endpoints. You can review those specifications here.

## oData Spec

https://www.odata.org/documentation/

## JSON Patch

http://jsonpatch.com/