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

# FAQ

## What is the AuthGroup Admin Portal product and why can't I edit its information?

At the end of the day, the point of UE Auth is to validate a user's access privileges in both simple b2c apps and complicated b2b enterprise solutions that need to take licensing (product access) into consideration. In other words, UE Auth manages permissions; therefore, it makes sense that UE Auth manage its own permissions and product access as well. In order to do so, UE Auth must represent or mirror itself within its own object relationship model. To that end, when you create an AuthGroup, UE Auth automatically creates an internal organization to represent your company and an administrative domain associated to that organization. Remember that in the UE Auth object relationship model ([see here for a reminder](https://github.com/UnitedEffects/ueauth/wiki/Overview#object-relationships)), permissions are associated to a user through the assignment of domains and roles. What this means is that we need a product created in your AuthGroup with all of the permissions and roles necessary which represents the AuthGroup itself, then we need to assign this product to your internal domain and organization, and finally we must assign that domain and appropriate Admin role to you (the assumed AuthGroup Admin) or others. We call this auto generated product the AuthGroup Admin Portal.

## What is the Organization Admin Portal product and why can't I edit its information?

Please read the previous FAQ above as it relates and this response assumes you have.
Once the AuthGroup Admin Portal product is created, it can be applied to domains and organizations to provide access. This AuthGroup Admin Portal has permissions and roles associated to it which can act upon all organizations, products, and users within your AuthGroup. You must be very careful who is provided access or can even see these roles and permissions. When you create an organization, especially one that represents an external entity like a customer, you will want to empower a user from that customer to act as an admin for that organization. Technically, you could associate the AuthGroup Admin Portal product to this new customer organization to accomplish this goal, but you would be taking very large risk. Once associated, anyone in that organization would have Admin privileges across other organizations, which is generally an unacceptable situation. We remedy this risk by auto creating a second product upon the creation of the AuthGroup called Organization Admin Portal. This is a product with a much smaller set of permissions and roles attributed that can be used to access a smaller footprint of the UE Auth API and functionality. When you create your customer organization, you simply associate this less risky product to then fully empower the organization admin you then assign.

## What are the /api/{group}/checkforupdates and /api/{group}/updatecore endpoints for in the API?

Because UE Auth mirrors itself with the creation of every AuthGroup in order to provide access, there is no central set of Permissions and Roles for the auto generated products (AuthGroup Admin Portal and Organization Admin Portal) being defined. Instead, that data is hardcoded and maintained in the ./init folder of this repository. As changes are required and made, permissions are either added or deprecated, and roles are updated. There is also a file there that versions these changes. The /checkforupdates endpoint checks that file and tells you if your AuthGroup's products are up to date or not. The /updatecore endpoint actually updates your local data instance to match the latest version.

## What are some examples of organizations?

Organizations can be any segregated group of users. Typically, organizations will represent an internal tenant model for your own customers. Organizations carry an 'externalId' property to allow an association between the org and any internal tenant model you may have. That said, organizations can represent other groupings as well. For example, you may create an organization to represent an internal department.

## What are some examples of domains I may want to create?

Domains allow for additional segregation within the context of an organization. Additionally, user access must occur through a domain. That means that in order for a user (Account) to be provided access to a product within the organization, that product must first be associated to a domain and then that domain associated to the user. This abstraction of product to user allows for separations of concerns with regards to access at a high level. As an example, when an organization is created, a single associated domain is always generated called the "Administrative Domain". This domain has access to every product the overall organization has access to, including the Organization Admin Portal (see second FAQ). This domain is auto created so that the organization admin role can be assigned to a user. As an organization admin, you can then create new domains or add users and associate domains and roles to those users. Every user you associate to the "Administrative Domain" would have access (though not necessary permissions/roles) to the Organization Admin Portal, and so it is good practice to only add those users to the Admin Domain which need to manage the organization itself ([see example here](https://github.com/UnitedEffects/ueauth/wiki/Overview#example)). To adhere to this practice, you will then need to create a different primary domain to which you only associate the product desired. Users other than organization admins are then associated to this new primary domain. From here, domains can separate access in many ways. If your product has a "live" and "test" environment associated, a live domain or a test domain could be created to seperate access. If the organization has a global present, geographic domains such as Europe or US could be created.

## How do I query users in my organization?

https://qa.ueauth.io/swagger#/Organization%20Users/getAccountsByOrg
* GET /api/{group}/organization/{org}/accounts

## How do I query all the products my organization has access to?

Simply query your Organization first: https://qa.ueauth.io/swagger#/Organizations/getOrg
* GET /api/{group}/organizations/{id}
In the response body, you will see a property called "associatedProducts". These are the products your organization has access to.
```json
{
  "type": "Organization",
  "data": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "modifiedAt": "2021-10-18T19:32:23.530Z",
    "createdAt": "2021-10-18T19:32:23.530Z",
    "modifiedBy": "string",
    "createdBy": "string",
    "authGroup": "string",
    "active": true,
    "associatedProducts": [
      "string"
    ],
    "externalId": "string",
    "name": "string",
    "description": "string",
    "type": "customer",
    "contactName": "string",
    "contactAddress": "string",
    "contactPhone": "string",
    "contactEmail": "user@example.com",
    "emailDomains": [
      "example.com"
    ],
    "access": {
      "required": false,
      "terms": "string",
      "termsVersion": "string"
    },
    "meta": "string"
  }
}
```
## What does it mean to define access.required = true on my organization?

Users whom you associate to your organization will not have access until the accept the terms you've defined. See the UserAccess API endpoints for details: https://qa.ueauth.io/swagger#/User%20Access/acceptOrDeclineOrg

## How do I query all users in a specific domain?

Use this endpoint (same as all users in an org) and filter using oData with $filter = domains eq 'your-domain-uuid': https://qa.ueauth.io/swagger#/Organization%20Users/getAccountsByOrg
* GET /api/{group}/organization/{org}/accounts?$filter=domains eq 'your-domain-uuid'

## How do I query all the domains in an organization?

Assuming you have the correct permissions: https://qa.ueauth.io/swagger#/Domains/getDomains
* GET /api/{group}/organizations/{org}/domains

## How do I query all the organizations in an AuthGroup?

Assuming you have the correct permissions: https://qa.ueauth.io/swagger#/Organizations/get_api__group__organizations
* GET /api/{group}/organizations

# Important Tips and Examples

## ROOT_GROUP_REGISTRATION_UI_URL

This environment variable should point to your implementation of final registration of an authgroup. It is optional. If included, whenever a new authgroup is created, and if notifications are enabled, an email will be sent to the creator of the authgroup with a link to https://ROOT_GROUP_REGISTRATION_UI_URL?group=YOURGROUP&code=InitialAccessToken. This allows them to complete registration if it was interrupted for some reason. Remember, that UE Auth is not serving or providing this URL/UI.

## OIDC Scopes with Clients

This service is an OAuth2 and OIDC provider. What that means is that you can create clients limited to scopes, providing those scopes are also defined for your Auth Group OP scopes. If you do this you will receive an error whenever you request an authorization against that client on anything but the scopes explicitly added to the client. This is normal. What might trip you up is if you explicitly define scopes and then attempt to do an OIDC authorization, which would require the openid scope. This is not defaulted and if you want your client with limited scopes to also respect the OIDC flows, you will need to also add the "openid" scope.

## Multiple Audience (AUD) as Array

If you request an audience as a single string of multiple urls delimited by spaces (i.e. http:example1.com http:example2.com) they will be parsed as an array in the resulting jwt token.

## Login Without Consent Screen

You can apply "client_skip_consent" = true to a client definition's metadata and this will signal the interaction to assume consent. Only do this for first-party clients (those controlled by the authgroup).

## Assets and Fonts

The primary CSS, JS and Images used for the UIs are served from "https://assets.uecore.io/". The service can be configured to utilize them or from that address through the environment variable STATIC_ASSETS set in CICD/config.js (.env.dev.json.STATIC_ASSETS). If you want to copy the files from assets.uecore.io and serve them directly from this code, simply add them under the ./public directory and change the value of STATIC_ASSETS to "/". You can also point to any other source for these files you wish and update them as desired with this configuration. Additionally, we have included a CUSTOM_FONTS_URL configuration which should point to a "fonts.css" file. If you set this configuration, that file and all subsequent font definitions it points to will be loaded as well. You may then need to update the other asset files to utilize those fonts.

## Client Session End Links (Logout)

* /{authGroup}/session/end?client_id={your-client-id}&post_logout_redirect_uri={your-redirect-url}
  * You can pass client_id, id_token_hint (the id token itself), post_logout_redirect_uri, state, or other OIDC params
  * You should always include the post_logout_redirect_uri with a client_id or id_token_hint to make sure the user is directed appropriately. NOTE, if you do not and you click cancel, you'll still see the success page
  * post_logout_redirect_uris must be registered to the client being used for login/logout. The default authgroup client will have the UE Core URL and the AuthGroup primary domain registered.

## Headless OIDC Logout

With the rpInitiatedLogout feature enabled, it is possible to initiate logout using the /{group}/session/end endpoint. In UEAuth, you can also do this headless by passing the query parameter json=true to this endpoint. This will return the necessary data for you to confirm the logout with a GET request to /{group}/session/end/confirm using x-www-form-urlencoded parameters "xsrf={secret}" and "logout=yes". The response to this endpoint will be a redirect GET with html as data. At the moment this is unavoidable; however, you can validate your information by reading the header, where a parameter called "json-data" will include a stringified JSON object with the information you need to validate success (assuming you don't want to parse the html). So the steps for headless logout are:

1. GET /{group}/session/end?json=true
  * make note of your secret
2. POST /{group}/session/end/confirm (x-www-form-urlencoded)
  * xsrf=secret
  * logout=yes
  * read the resulting header "json-data" or parse html response

## Logout Without Prompt

It is possible to logout without having to click through the confirmation prompt. This feature only works for specific clients, not globally. Additionally, this only works when you include a post_logout_redirect_uri on logout (the redirect uri itself requires that you include an id_token_hint or client_id). To do this the following configurations must be set:

1. On your client, ensure you have set client_optional_skip_logout_prompt=true
2. In the browser, navigate or link to /{group}/session/end?skipPrompt=true&post_logout_redirect_uri=[your redirect uri]&client_id=[your client id]
  * Note: you could use id_token_hint and your id_token instead of the client_id

This will load session/end screen and auto submit the form to move past and redirect to the provided uri

## Whitelisted UI APIs

These are APIs specifically to allow functionality to the UE Core UI. These endpoints are not secured via OIDC but are only accessible through whitelisted hosts as a precaution.

* GET prettyName check
* GET group client Id
* POST password reset

Copyright (c) 2021 [United Effects LLC](https://unitedeffects.com), all rights reserved.