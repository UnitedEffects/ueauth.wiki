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

UE Auth allows the configuration and usage of federated authorization both globally to predefined Identity Providers persisted at an Auth Group level or specifically tied to an Organization and only accessible when requested with an "org=ORGANIZATION-ID" on the OIDC /auth endpoint.

## Assumptions

* It is assumed you are generally familiar with OIDC and Oauth2 flows such as Authorization Code
* It is assumed you are generally familiar with how federating to an external identity provider is accomplished from a flow perspective

## Very High Level Interactions

The easiest way to explain the implementation is to start with a series of use cases from which you can infer other possible configurations. To help, the following diagram explains some of the interactions and object relationships.

![Diagram Depicting Federation in UE Auth](https://info.unitedeffects.com/docs/ssorelations.png)

### Auth Groups

You can see below an example of how an Auth Group persists federation options. You can read about each property of the authGroup Object at the bottom of the [swagger spec](https://qa.ueauth.io/swagger) or by reviewing the return object of the [GET /api/{group}/id API](https://qa.ueauth.io/api#tag/Auth-Groups/paths/~1api~1group~1{id}/get).

```javascript
{
	...restOfAuthGroup,
	"config": {
		...restOfConfig
        "federate": {
          "oidc": [
            {
              "provider": "google",
              "buttonType": "google",
              "name": "Google Standard",
              "buttonText": "Sign-in with Google",
              "PKCE": false,
              "client_id": "your-client-id",
              "client_secret": "your-secret",
              "response_type": "code",
              "grant_type": "authorization_code",
              "discovery_url": "https://accounts.google.com/.well-known/openid-configuration",
              "scopes": [
                "email"
              ]
            },
            {
              "provider": "custom",
              "buttonType": "standard",
              "name": "Random Identity Provider",
              "buttonText": "Sign-in with Random",
              "PKCE": true,
              "client_id": "your-client-id",
              "response_type": "code",
              "grant_type": "authorization_code",
              "discovery_url": "https://IPDOMAINHERE.com/.well-known/openid-configuration",
              "scopes": [
                "email"
              ]
            }
          ],
          "oauth2": [
		  	{
				"name":"LinkedIn Test",
				"provider":"linkedin",
				"buttonType":"linkedin",
				"buttonText":"Sign in with LinkedIn",
				"PKCE":false,
				"client_id":"YOUR-CLIENT-ID",
				"client_secret":"YOUR-CLIENT-SECRET",
				"scopes": ["r_liteprofile","r_emailaddress"],
				"accessTokenUri":"https://www.linkedin.com/oauth/v2/accessToken",
				"authorizationUri":"https://www.linkedin.com/oauth/v2/authorization",
				"profileUri":"https://api.linkedin.com/v2/me"
    		}
          ]
        }
	}
}
```

If an Auth Group were configured as above, there would be 3 possible globally available federation options:

* **Google** - Where the components for encoding as a string are: "specification" = "oidc", "provider" = "google", and "name" = "google_standard". ENCODED = "oidc.google.google_standard"
* **Custom** - Where the components for encoding as a string are: "specification" = "oidc", "provider" = "custom", and "name" = "random_identity_provider". ENCODED = "oidc.custom.random_identity_provider"
* **LinkedIn** - Where the components for encoding as a string are: "specification" = "oauth2", "provider" = "linkedin", and "name" = "linkedin_test". ENCODED = "oauth2.linkedin.linkedin_test"

### Supported Social Login Providers

The following provider types are supported by UE Auth: Google, LinkedIn, GitHub, Microsoft, and Apple.

Some of these providers are absolutely not standard implementations (examples provided later in this document):

* Google - Standard OIDC
* LinkedIn - NOT STANDARD OAuth2
* GitHub - Standard OAuth2
* Microsoft - Srandard ODIC
* Apple - NOT STANDARD OIDC
* More on deck...

Where the implementation is not standard, UE Auth obfuscates the details so you don't have to worry about it. Whenever you use the "custom" provider type, you are implementing a standard implementation for either OIDC or OAuth2.

### Organization SSO

While the AuthGroup can configure multiple options to use on Products, an Organization can only configure one SSO connection of any supported type. Technically, there is nothing preventing an Organization from implementing one of the Social providers; however, they will likely want to implement their own custom in-house IDP.

```javascript
{
	"id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
	"externalId": "some-customer-used-id",
	"name": "Company Inc.",
	...restOfOrganization,
    "restrictEmailDomains": true,
    "emailDomains": [
      "example.com"
    ],
    "ssoLimit": true,
    "ssoAddAccountToOrg": true,
    "sso": {
      "oidc": {
        "buttonType": "standard",
        "name": "Company SSO",
        "buttonText": "SSO with Company Inc",
        "PKCE": true,
        "client_id": "your-client-id",
        "response_type": "code",
        "grant_type": "authorization_code",
        "discovery_url": "https://IPDOMAINHERE.com/.well-known/openid-configuration",
        "scopes": [
          "email"
        ]
      }
    }
}
```

**NOTE** - A provider is not listed here because the provider is the company/organization. When encoded, "provider" = "org:3fa85f64-5717-4562-b3fc-2c963f66afa6". ENCODED = "oidc.org:3fa85f64-5717-4562-b3fc-2c963f66afa6.company_inc". When referencing an organization, it is also acceptable to use the externalId. In that case the ENCODED = "oidc.org:some-customer-used-id.company_inc".

#### Other Org Options

* **ssoLimit** - When true, this would actually remove all Auth Group configured SSO options except for the Organization one. Client must be configured to allow this.
* **ssoAddAccountToOrg** - When true, if the Organization SSO is used for login (AND ONLY IF THAT SSO IS USED), that Account is added to the Organization for access, though no permissions (domains and roles) are applied. **It is highly recommended that you do not set this to true unless you've also enabled "restrictEmailDomains" with a list of "emailDomains".**
* **restrictEmailDomains** - When true, this will force a check on the Accout email address if the Organization SSO options is used
* **emailDomains** - An array of possible email domains that are allowed (e.g. "example.com")


### Redirect URIs

Typically, SSO integration requires creating and configuring a Client on the other Identity Provider (IdP). To do this, you will need to specify a valid redirect URL to which the IdP will pass along the user. When you create a provider in either an Auth Group or Organization, it will auto generate this URL and provided it to you so you can update the clietn in the external IdP. The format, should you wish to preempt this auto generation, is:

https://YOURUEAUTHDOMAIN.com/{authGroup}/interaction/callback/{specification}/{provider}/{name}

* **Auth Group Google Example**: https://YOURUEAUTHDOMAIN.com/{authGroup}/interaction/callback/oidc/google/google_standard
* **Auth Group LinkedIn Example**: https://YOURUEAUTHDOMAIN.com/{authGroup}/interaction/callback/oauth2/linkedin/linkedin_test
* **Organization SSO Example**: https://YOURUEAUTHDOMAIN.com/{authGroup}/interaction/callback/oidc/org:3fa85f64-5717-4562-b3fc-2c963f66afa6/company_sso
* **Organization SSO Example with External ID**: https://YOURUEAUTHDOMAIN.com/{authGroup}/interaction/callback/oidc/org:some-customer-used-id/company_sso

In general, when configuring redirects for Organizations, its best to add both the URL with the ID and the URL with the external ID. You should also add additional URLs to cover custom domains if that has been implemented.

### Clients

## Use Cases

### Creating a Direct to Consumer (B2C) App with Social Login Options

