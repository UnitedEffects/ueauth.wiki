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

# OIDC Specification

We will eventually include a detailed overview of the OIDC specification as it applies to our implementation; however, there are a number of available documented overviews which apply and can be used in the interim. The core OIDC provider library we are using is actually an open source project which has done a good job of documenting the specifics of the OIDC implementation coded there. We have abstracted most of this functionality into our AuthGroup configuration via REST; however, if you are interested you can review [here](https://github.com/panva/node-oidc-provider/blob/main/docs/README.md). Additionally, the OIDC specification itself, including links and common client interface approaches can be found here: https://openid.net/developers/specs/

If you need help or have questions, please feel free to create an issue (recommended), message us, or send an email to [United Effects](mailto:team@unitedeffects.com)

## API Documentation

Our entire API is meticulously documented and can be reviewed here: https://qa.ueauth.io/api

## Code Authorization Flow Example - Run Locally

While UE Auth allows you to create any clients you wish to enable authentication against any application you wish, the UEAuth API itself expects tokens which indicate an audience, typically jwts. The below is an example of the Code Authorization flow process which will result in a jwt token with audience defined.

* **LOGIN REQUEST** - http://localhost:3000/root/auth?
  <br>response_type=code id_token&
  <br>client_id=[CLIENTID]&
  <br>redirect_uri=https://qa.ueauth.io&
  <br>resource=http://localhost:3000/[AUTHGROUP]&
  <br>scope=openid core:read email username&
  <br>nonce=123&
  <br>state=123
    * Notice this is requesting a resource for an AccessToken
    * This should allow you to login with a username and password and then redirect to provide a code and id_token in the query parameter of the browser url
    * Notice also that we are requesting both id_token scopes and access_token scopes
    * You follow this with a token request, presented as a curl statement here...

* **TOKEN REQUEST**
    * curl -X 'POST' \
'http://localhost:3000/root/token' \
-H 'accept: application/json' \
-H 'Content-Type: application/x-www-form-urlencoded' \
-d 'client_secret=[CLIENTSECRET]&
<br>redirect_uri=https://qa.ueauth.io &
<br>code=[CODERECIEVED]&
<br>client_id=[CLIENTID]&
<br>grant_type=authorization_code'
    * This should respond with an access_token and your id_token

# GET and PATCH

We use oData for GET endpoints and the JSON Patch specification for Patch endpoints. You can review those specifications here.

## oData Spec

https://www.odata.org/documentation/

## JSON Patch

http://jsonpatch.com/