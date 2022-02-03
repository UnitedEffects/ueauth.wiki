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

# Getting Started Locally

In order to run this code locally, you will need to follow the [Local Setup](https://github.com/UnitedEffects/ueauth/wiki/Local-Setup) instructions. Do that first and then come back to this page. In all of the instructions below, replace qa.ueauth.io with localhost:3000 and it will operate exactly the same.

# Manual Quick Start with the Demo

1. Navigate to https://qa.ueauth.io/swagger
2. Access the [Group creation API - POST /api/group](https://qa.ueauth.io/swagger#/Auth%20Groups/post_api_group)
3. Click "Try it out" and define the POST request object ensuring the required fields are defined:
```json
{
  "name": "Your Group Name",
  "prettyName": "url_safe_name",
  "owner": "you@example.com",
  "locked": false,
  "primaryDomain": "https://example.com",
  "primaryEmail": "info@example.com"
}
```
4. Make the request and take note of the response properties. One of them will be an initialAccessToken. Another property will be the securityExpiration, which is how long you have to create your account and activate the AuthGroup before it auto deletes.
5. Access the [Account creation API - POST /api/url_safe_name/account](https://qa.ueauth.io/swagger#/Users/writeAccount)
6. Click the Authorization button and paste the initialAccessToken from step 4 into the bearer field
7. Click "Try it out" and define the POST request object for the account. Make sure you use the same email address you used to define the Owner when you created your AuthGroup - your@example.com
```json
{
  "username": "you@example.com",
  "email": "you@example.com",
  "password": "yourpassword"
}
```
8. Make the request. This will create your account, activate your AuthGroup, provide a oAuth Client with client_id and client_secret, initialize the primary products, organizations and domains and finally associate you to those products so you have full Admin privileges.
9. Access your well-known URL here: https://qa.ueauth.io/url_safe_name/.well-known/openid-configuration

## ACCESS TOKEN EXAMPLE - Code Authorization

### Config.UI_PKCE_REQUIRED SET TO FALSE

* **LOGIN REQUEST** - https://qa.ueauth.io/url_safe_name/auth?
  <br>response_type=code id_token&
  <br>client_id=[CLIENTID]&
  <br>redirect_uri=https://qa.ueauth.io&
  <br>resource=https://qa.ueauth.io/url_safe_name&
  <br>scope=openid core:read access email username&
  <br>nonce=123&
  <br>state=123
    * This should allow you to login with a username and password and then redirect to provide a code and id_token in the query parameter of the browser url
    * Notice also that we are requesting both id_token scopes and access_token scopes
    * You follow this with a token request, presented as a curl statement here...

* **TOKEN REQUEST** - curl -X 'POST' \
'https://qa.ueauth.io/url_safe_name/token' \
-H 'accept: application/json' \
-H 'Content-Type: application/x-www-form-urlencoded' \
-d 'client_secret=[CLIENTSECRET]&
<br>redirect_uri=https://qa.ueauth.io &
<br>code=[CODERECIEVED]&
<br>client_id=[CLIENTID]&
<br>grant_type=authorization_code'
    * This should respond with an access_token and your id_token

### Config.UI_PKCE_REQUIRED SET TO TRUE

* NOTE: When this configuration is true, default clients of an AuthGroup are created with "token_endpoint_auth_method" = "none"
* Generate a CODE_VERIFIER and CODE_CHALLENGE using the testing tool located in this repository at ./test/tool/codeChallenge.js
* **LOGIN REQUEST** - https://qa.ueauth.io/url_safe_name/auth?
  <br>response_type=code id_token&
  <br>client_id=[CLIENTID]&
  <br>code_challenge=[CODE_CHALLENGE]&
  <br>code_challenge_method=s256&
  <br>redirect_uri=https://qa.ueauth.io&
  <br>resource=https://qa.ueauth.io/url_safe_name&
  <br>scope=openid core:read access email username&
  <br>nonce=123&
  <br>state=123
    * This should allow you to login with a username and password and then redirect to provide a code and id_token in the query parameter of the browser url
    * Notice also that we are requesting both id_token scopes and access_token scopes
    * You follow this with a token request, presented as a curl statement here...

* **TOKEN REQUEST** - curl -X 'POST' \
'https://qa.ueauth.io/url_safe_name/token' \
-H 'accept: application/json' \
-H 'Content-Type: application/x-www-form-urlencoded' \
-d 'code_verifier=[CODE_VERIFIER]&
<br>redirect_uri=https://qa.ueauth.io &
<br>code=[CODERECIEVED]&
<br>client_id=[CLIENTID]&
<br>grant_type=authorization_code'
    * This should respond with an access_token and your id_token

# AuthGroup Setup

Once you are able to obtain a token, you can begin configuring your AuthGroup to operate as needed. You can review the features available in the [AuthGroup Config](https://github.com/UnitedEffects/ueauth/wiki/AuthGroup-Configuration) pages.

Copyright (c) 2021 [United Effects LLC](https://unitedeffects.com), all rights reserved.