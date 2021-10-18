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

# FAQ

Coming Soon...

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