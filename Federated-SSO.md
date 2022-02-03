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

Updating a UE Auth Client is still done through the standard OIDC /reg endpoint; however, a few additional properties are enabled to connect these pieces:

```javascript
{
  "client_id": "6fa95f64-5717-4562-b3fc-2c963zdafa3"
  ...restOfClientProperties,
  "client_federation_options": [
    "oidc.google.google_standard",
    "oauth2.linkedin.linkedin_test"
  ],
  "client_allow_org_federation": true,
  "client_skip_consent": false,
  "client_optional_skip_logout_prompt": false,
  "associated_product": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

* **client_federation_options** - You can see that two of our Auth Group encoded federation options are entered into this array. This means that when a login screen is generated with this client_id, these options will be represented as login buttons on the screen. Additionally, you will notice that the Organization SSO option is NOT listed here, and it should never be listed here. Organization federation options are handled on a case by case basis and injected into the mix only if the /auth url includes ?org=3fa85f64-5717-4562-b3fc-2c963f66afa6 or ?org=some-customer-used-id (using examples from above). Org SSO is an automated process and does not require additional configuration.
* **client_allow_org_federation** - If this is false, the Organization SSO option/settings will never be display or processed. If you wish your product to respect an Organization's custom SSO settings, set this to true.
* **client_skip_consent** - Indirectly related, when true, this would auto-authorize on the authorization screen everytime and not wait for user input
* **client_optional_skip_logout_prompt** - Indirectly related, when true, this would skip the prompt when logout (/{group}/session/end) is called
* **associated_product** - Clients are the technical components that make up Products. This is a field to associate your Client to a Product Id.


## Use Cases

### Creating a Direct to Consumer (B2C) App with Social Login Options

1. Add the Social Login Federation SSO options you wish to make available to the Auth Group as described above using [PATCH /api/{group}/{id}](https://qa.ueauth.io/api#tag/Auth-Groups/paths/~1api~1group~1{id}/patch)
	* See below for example configurations of the supported Social Logins
2. Create a Product representing the App: [POST /api/{group}/product ](https://qa.ueauth.io/api#operation/createProduct)
3. Create a Client to allow a login experience for your App and ensure you represent the Social SSO options you want to include using their encodings as described above: [POST /{group}/reg](https://qa.ueauth.io/api#tag/OIDC/paths/~1{group}~1reg/post)
	* remember that you'll need to request an initial access token to use the /reg endpoint
	
```javascript
// Example client post assuming we configured Google and LinkedIn as in the previous example
{
  "application_type": "web",
  "grant_types": ["authorization_code"],
  "post_logout_redirect_uris": ["https://yourapp.com/signout"],
  "response_types": ["code"],
  "token_endpoint_auth_method": "none",
  "introspection_endpoint_auth_method": "none",
  "revocation_endpoint_auth_method": "none",
  "client_name": "My Awesome App",
  "client_label": "login",
  "redirect_uris": ["https://yourapp.com/signin"],
  "client_skip_consent": false,
  "client_optional_skip_logout_prompt": false,
  "associated_product": "your-product-id-from-step-2",
  "register_url": "https://yourapp.com/register",
  "tos_url": "https://yourapp.com/termsofservice",
  "policy_url": "https://yourapp.com/privacypolicy",
  "client_federation_options": [
    "oidc.google.google_standard",
    "oauth2.linkedin.linkedin_test"
  ],
  "client_allow_org_federation": false
}

```

4. Direct your users to Login: https://YOURUEUATHDOMAIN.com/{group}/auth?client_id=client_id_from_step_3&response_type=code&redirect_uri=https://yourapp.com/signin&scope=openid&state=abc123&resource=https://YOURAPPAPI.com&nonce=123abc"
5. Configure your app with an OIDC client to interpret the incoming tokens and validate the resource (audience)

### Creating a B2B Enterprise Application with Per Customer SSO

1. Create a Product representing the App: [POST /api/{group}/product ](https://qa.ueauth.io/api#operation/createProduct)
2. (optional) Create some permissions for your Product ([see an overview of the Permissions system](https://github.com/UnitedEffects/ueauth/wiki/UE-Auth-Permissions)): [POST /api/{group}/permissions](https://qa.ueauth.io/api#operation/createPermission)
3. (optional) Create some global roles to organize the permissions in step 2: [POST /api/{group}/roles](https://qa.ueauth.io/api#operation/createRole)
4. Create a Client to allow a login experience for your Application. Since this is an Enterprise app, you do not need to (though you can if you want to) include any of the social login options from the previous example; however, you will want to ensure that organizations can configure their own SSO: [POST /{group}/reg](https://qa.ueauth.io/api#tag/OIDC/paths/~1{group}~1reg/post)
	* remember that you'll need to request an initial access token to use the /reg endpoint
	
```javascript
// Example client post assuming we have no global SSO configs and want orgs to be able to create their own SSO
{
  "application_type": "web",
  "grant_types": ["authorization_code"],
  "post_logout_redirect_uris": ["https://yourapp.com/signout"],
  "response_types": ["code"],
  "token_endpoint_auth_method": "none",
  "introspection_endpoint_auth_method": "none",
  "revocation_endpoint_auth_method": "none",
  "client_name": "My Awesome App",
  "client_label": "login",
  "redirect_uris": ["https://yourapp.com/signin"],
  "client_skip_consent": false,
  "client_optional_skip_logout_prompt": false,
  "associated_product": "your-product-id-from-step-2",
  "register_url": "https://yourapp.com/register",
  "tos_url": "https://yourapp.com/termsofservice",
  "policy_url": "https://yourapp.com/privacypolicy",
  "client_federation_options": [],
  "client_allow_org_federation": true
}

```

5. Create an Organization representing your customer and configure SSO options: [POST /api/{group}/organization](https://qa.ueauth.io/api#tag/Organizations/paths/~1api~1{group}~1organizations/post)

```javascript
// Example organization post assuming we want to configure OIDC SSO
{
{
  "externalId": "123456789",
  "name": "Acme Rockets Inc.",
  "description": "Acme Rockets is proud to serve the US coyote population for the better part of 70 years.",
  "type": "customer",
  "contactName": "Jill Anyone",
  "contactAddress": "123 Main St. Gotham, XY 12345",
  "contactPhone": "111-555-1234",
  "contactEmail": "help@acmerockets.com",
  "restrictEmailDomains": true,
  "emailDomains": [
    "acmerockets.com"
  ],
  "access": {
    "required": true,
    "terms": "https://acmerockets.com/termsofaccess",
    "termsVersion": "1"
  },
  "profileNotifications": true,
  "ssoLimit": true,
  "ssoAddAccountToOrg": true,
  "sso": {
    "oidc": {
      "name": "Acme Rockets Login",
      "buttonText": "Acme Rockets SSO",
      "PKCE": false,
      "client_id": "acme-rockets-idp-client-id",
      "client_secret": "acme-rockets-idp-client-secret",
      "response_type": "code",
      "grant_type": "authorization_code",
      "discovery_url": "https://acmerockets.com/auth/.well-known/openid-configuration",
      "scopes": [
        "email"
      ]
    }
  }
}
}

```

6. The above post will create the Org and an Administrative Domain. We need to bootstrap user access by creating the first administrative user (i.e. Customer/Organizatino Admin) and ensuring they have the UE Auth OrganizationAdmin role.
	* First create and add the user who will be admin to this organization in one step using [PUT /api/{group}/organization/{orgId}/account](https://qa.ueauth.io/api#operation/writeAccountToOrg)
	* Next add the admin domain and admin role to the user using [PUT /api/{group}/organization/{orgId}/account/{accountId}](https://qa.ueauth.io/api#operation/defineUserAccess)
7. Direct your users to customer specific login and include the "access" scope: https://YOURUEUATHDOMAIN.com/{group}/auth?client_id=client_id_from_step_3&response_type=code&redirect_uri=https://yourapp.com/signin&scope=openid access&state=abc123&resource=https://YOURAPPAPI.com&nonce=123abc&org=123456789"
	* They will see a button called "Acme Rockets SSO"
	* Your admin will be able to login this way
	* Others will also be able to login this way assuming they have email addresses anding in "acmerockets.com"
	* As users login, they will automatically be added to the organization
	* The Admin can then set them up appropriately with permissions
8. Configure your app with an OIDC client to interpret the incoming tokens and validate the resource (audience) and access permissions. You can inspect all permissions using [GET /api/{group}/access/validate](https://qa.ueauth.io/api#tag/Validate-Access)

## Social Login Configuration PATCH Requests

The following are example Auth Group PATCH requests for supported Social Logins. These are just a reference, though they should work as is:

### Google

```json
[
  {
    "op": "add",
    "path": "/config/federate/oidc/-",
    "value": {
		"name":"Google Example",
		"provider":"google",
		"buttonType":"google",
		"buttonText":"Sign in with Google",
		"PKCE":false,
		"scopes":["email"],
		"client_id":"GOOGLE-PROVIDED-CLIENT-ID",
		"client_secret":"GOOGLE-PROVIDED-CLIENT-SECRET",
		"discovery_url":"https://accounts.google.com/.well-known/openid-configuration"
    }
  }
]
```

### LinkedIn

```json
[
  {
    "op": "add",
    "path": "/config/federate/oauth2/-",
    "value": {
		"name":"LinkedIn Example",
		"provider":"linkedin",
		"buttonType":"linkedin",
		"buttonText":"Sign in with LinkedIn",
		"PKCE":false,
		"client_id":"LINKDEDIN-PROVIDED-CLIENT-ID",
		"client_secret":"LINKDEDIN-PROVIDED-CLIENT-SECRET",
		"scopes": ["r_liteprofile","r_emailaddress"],
		"accessTokenUri":"https://www.linkedin.com/oauth/v2/accessToken",
		"authorizationUri":"https://www.linkedin.com/oauth/v2/authorization",
		"profileUri":"https://api.linkedin.com/v2/me"
    }
  }
]
```

### Microsoft

```json
[
  {
    "op": "add",
    "path": "/config/federate/oidc/-",
    "value": {
		"name":"Office365",
		"provider":"microsoft",
		"buttonType":"standard",
		"buttonText":"Sign in with Microsoft",
		"PKCE": false,
		"scopes":["email"],
		"client_id":"MICROSOFT-CLIENT-ID",
		"client_secret":"MICROSOFT-CLIENT-SECRET",
		"scopes": ["email"],
		"discovery_url": "https://login.microsoftonline.com/common/v2.0/.well-known/openid-configuration"
    }
  }
]
```

### GitHub

```json
[
  {
    "op": "add",
    "path": "/config/federate/oauth2/-",
    "value": {
		"name":"GitHub Example",
		"provider":"github",
		"buttonType":"standard",
		"buttonText":"Sign in with GitHub",
		"client_id":"GITHUB-CLIENT-ID",
		"client_secret":"GITHUB-CLIENT-SECRET",
		"scopes": ["email","profile"],
		"accessTokenUri":"https://github.com/login/oauth/access_token",
		"authorizationUri":"https://github.com/login/oauth/authorize",
		"profileUri":"https://api.github.com/user"
    }
  }
]
```

### Apple

```json
[
  {
    "op": "add",
    "path": "/config/federate/oidc/-",
    "value": {
		"name":"Apple Example",
		"provider":"apple",
		"buttonType":"standard",
		"buttonText":"Sign in with Apple",
		"PKCE":false,
		"client_id":"com.YOUR.APPLECLIENT",
		"client_secret": "APPLE-CLIENT-SECRET",
		"scopes": ["name", "email"],
		"discovery_url":"https://appleid.apple.com/.well-known/openid-configuration"
    }
  }
]

```
