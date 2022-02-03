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
* [Federated SSO](https://github.com/UnitedEffects/ueauth/wiki/Federated-SSO)
* [FAQ & Tips](https://github.com/UnitedEffects/ueauth/wiki/FAQ-and-Tips)

UE Auth allows the configuration and usage of federated authorization both globally to predefined Identity Providers persisted at an Auth Group level or specifically tied to an Organization and only accessible when requested with an "org=ORGANIZATION-ID" on the OIDC /auth endpoint. The easiest way to explain the implementation is to start with a series of use cases from which you can infer other possible configurations.

## Use Cases