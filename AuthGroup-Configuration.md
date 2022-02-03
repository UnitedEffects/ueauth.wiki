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

# AuthGroup Object Specification
```json
{
	"type": "object",
	"additionalProperties": false,
	"properties": {
		"id": {
			"type": "string",
			"example": "V1StGXR8_Z5jdHi6B-myT",
			"description": "nanoid for this account"
		},
		"createdAt": {
			"type": "string",
			"format": "date-time",
			"description": "when the account was created"
		},
		"modifiedAt": {
			"type": "string",
			"format": "date-time",
			"description": "when was the account last modified"
		},
		"modifiedBy": {
			"type": "string",
			"description": "id of last modifier"
		},
		"active": {
			"type": "string"
		},
		"name": {
			"type": "string",
			"description": "name of the entity, org, or company creating this group"
		},
		"prettyName": {
			"type": "string",
			"description": "URL friendly alternative name that can be used instead of the id when referencing the group",
			"pattern": "^[a-zA-Z0-9-_]*$"
		},
		"owner": {
			"type": "string",
			"format": "email",
			"description": "Required to match to the first account added. Will be changed to account uuid after connection."
		},
		"locked": {
			"type": "boolean",
			"default": false,
			"description": "If true, no one can self register an account without an initial access code provided by an admin of the group."
		},
		"metadata": {
			"type": "object",
			"description": "extend this with additional data if needed"
		},
		"config": {
			"type": "object",
			"description": "these configurations alter how OIDC is processed",
			"properties": {
				"ttl": {
					"type": "object",
					"description": "milliseconds before expiration on all properties",
					"properties": {
						"accessToken": {
							"type": "number",
							"default": 3600
						},
						"authorizationCode": {
							"type": "number",
							"default": 600
						},
						"clientCredentials": {
							"type": "number",
							"default": 3600
						},
						"deviceCode": {
							"type": "number",
							"default": 3600
						},
						"idToken": {
							"type": "number",
							"default": 3600
						},
						"refreshToken": {
							"type": "number",
							"default": 86400
						},
						"interaction": {
							"type": "number",
							"default": 3600
						},
						"session": {
							"type": "number",
							"default": 864000
						},
						"grant": {
							"type": "number",
							"default": 864000
						}
					}
				},
				"requireVerified": {
					"type": "boolean",
					"default": false,
					"description": "when true, this ensures that only verified accounts can complete a login"
				},
				"autoVerify": {
					"type": "boolean",
					"default": false,
					"description": "when true, this sends a notification to a new account to verify automatically - MUST have notifications enabled first"
				},
				"passwordLessSupport": {
					"type": "boolean",
					"default": false,
					"description": "when true, this allows magic link emails for login - MUST have notification enabled first"
				},
				"centralPasswordReset": {
					"type": "boolean",
					"default": true,
					"description": "when true, this allows enables the centrally served password reset UI to be accessed publicly"
				},
				"scopes": {
					"type": "array",
					"description": "these are scopes that will be available to all clients within your authgroup oidc provider",
					"items": {
						"type": "string"
					}
				},
				"pkceRequired": {
					"type": "boolean",
					"description": "when this is true, only pkce logins are possible",
					"default": false
				},
				"ui": {
					"type": "object",
					"properties": {
						"skin": {
							"type": "object",
							"properties": {
								"splashImage": {
									"type": "string",
									"description": "this is the splash image used on login and authorization screens. there is a system default"
								},
								"bgGradientLow": {
									"type": "string",
									"description": "this is the background color lower end gradient color"
								},
								"bgGradientHigh": {
									"type": "string",
									"description": "this is the background color higher end gradient color"
								}
							}
						}
					}
				}
			}
		},
		"pluginOptions": {
			"type": "object",
			"description": "these are plugin configurations",
			"properties": {
				"notification": {
					"type": "object",
					"properties": {
						"enabled": {
							"type": "boolean",
							"default": false,
							"description": "allows notifications to be sent from the authgroup"
						},
						"ackRequiredOnOptional": {
							"type": "boolean",
							"default": false,
							"description": "some notifications are not absolutely required for functionality, if this is false, that functionality will continue and a warning will be sent on notification failure. If this is true, the functionality will fail on a notification fail."
						}
					}
				}
			}
		},
		"primaryDomain": {
			"type": "string",
			"format": "url",
			"description": "primary domain url"
		},
		"primaryTOS": {
			"type": "string",
			"format": "url",
			"description": "link to your company terms of service"
		},
		"primaryPrivacyPolicy": {
			"type": "string",
			"format": "url",
			"description": "link to your company privacy policy"
		},
		"primaryEmail": {
			"type": "string",
			"format": "email",
			"description": "this should be a contact email for your authgroup for assistance or inquiry"
		},
		"registerUrl": {
			"type": "string",
			"format": "url",
			"description": "link to your company primary registration link, if one exists. This will be overrided by client registration links."
		},
		"aliasDnsUi": {
			"type": "string",
			"description": "an alias DNS domain (example.com) that the authgroup may claim. This simply provides a record and does not actually implement custom domain check and dns registration functionality.",
			"format": "url"
		},
		"aliasDnsOIDC": {
			"type": "string",
			"description": "an alias DNS domain other than the aliasDnsUi (oidc.example.com) that the authgrup may claim for centralized UI interactions of the OIDC provider. This alias only applies to UI interactions and centralized screens, API calls will not work. This simply provides a record and does not actually implement custom domain check and dns registration functionality. NOT FULLY IMPLEMENTED YET.",
			"format": "url"
		},
	},
	"required": [
		"name",
		"owner",
		"prettyName",
		"primaryDomain",
		"primaryEmail"
	]
}
```

# AuthGroup Object Example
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