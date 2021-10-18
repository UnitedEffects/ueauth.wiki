## Contents

* [UE Auth](https://github.com/UnitedEffects/ueauth/wiki)
* [Overview](https://github.com/UnitedEffects/ueauth/wiki/Overview)
* [Getting Started](https://github.com/UnitedEffects/ueauth/wiki/Getting-Started)
* [Local Setup](https://github.com/UnitedEffects/ueauth/wiki/Local-Setup)
* [Specifications](https://github.com/UnitedEffects/ueauth/wiki/Specifications)
* System Configuration - Coming Soon
* [AuthGroup Configuration](https://github.com/UnitedEffects/ueauth/wiki/AuthGroup-Configuration)
* [Notification Plugin](https://github.com/UnitedEffects/ueauth/wiki/Notification-Plugin)
* [FAQ & Tips](https://github.com/UnitedEffects/ueauth/wiki/FAQ-and-Tips)

# AuthGroup Object
```json
{
    "id": "V1StGXR8_Z5jdHi6B-myT",
    "createdAt": "2021-10-18T18:01:52.942Z",
    "modifiedAt": "2021-10-18T18:01:52.942Z",
    "modifiedBy": "string",
    "active": "string",
    "name": "string",
    "prettyName": "string",
    "owner": "user@example.com",
    "locked": false,
    "metadata": {},
    "config": {
      "ttl": {
        "accessToken": 3600,
        "authorizationCode": 600,
        "clientCredentials": 3600,
        "deviceCode": 3600,
        "idToken": 3600,
        "refreshToken": 86400,
        "interaction": 3600,
        "session": 864000,
        "grant": 864000
      },
      "requireVerified": false,
      "autoVerify": false,
      "passwordLessSupport": false,
      "centralPasswordReset": true,
      "scopes": [
        "string"
      ],
      "pkceRequired": false,
      "customDomain": "string",
      "ui": {
        "skin": {
          "splashImage": "string",
          "bgGradientLow": "string",
          "bgGradientHigh": "string"
        }
      }
    },
    "pluginOptions": {
      "notification": {
        "enabled": false,
        "ackRequiredOnOptional": false
      }
    },
    "primaryDomain": "string",
    "primaryTOS": "string",
    "primaryPrivacyPolicy": "string",
    "primaryEmail": "user@example.com",
    "registerUrl": "string"
}
```

## Locked Groups

If you choose to lock your group upon creation, it means that users cannot self-register to the group. This is a good options for B2B organizations and applications where all users must be invited by the admin. In this case, they must be created by you the administrator first. You have several options to provide the now existing user with their credentials:

1. You can simply set a password and notify the user outside of the system of their password
2. (RECOMMENDED) You can activate autoVerify in your config (assuming notifications are enabled) and a verification notification will go to the user where they will both accept the account and set a new password
3. You can manually trigger an account verify flow using the operations/user API which results in the same flow as 2 above
4. You can ask the user to initiate a password reset (assuming notifications are enabled) and a notification will go to the user which will functionally give them their credentials through the password reset flow
5. You can manually trigger a password reset flow using the operations/user API which results in the same flow as 4 above

### NOTE
**As a time savings step, users can be created without having to define passwords for them using the generatePassword=true property on the Account create API.**

Copyright (c) 2021 [United Effects LLC](https://unitedeffects.com), all rights reserved.