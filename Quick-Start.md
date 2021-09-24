# On the Demo Site

**DISCLAIMER: DATA ON THE DEMO SITE IS EPHEMERAL AND MAY DISAPPEAR AT ANY MOMENT**

1. Go to: https://qa.ueauth.io/swagger#/Auth%20Groups/post_api_group
2. Click "Try it out", enter the following minimal body (feel free to add optional fields if you like) replacing values as appropriate, click Execute.
```
{
  "name": "YOUR AUTH GROUP NAME",
  "prettyName": "url_safe_name",
  "owner": "you@youremailaddress.com",
  "locked": false,
  "primaryDomain": "https://yourorgdomain.com"
}
```
3. The response will include an "initialAccessToken". Copy this token and go to: https://qa.ueauth.io/swagger#/Users/writeAccount
4. Click the lock icon and paste your "initialAccessToken" into the bearer field, click save. Click "Try it out" and in the "group" text input type the "url_safe_name" prettyName you entered above. For the body, enter the following, replacing your information as appropriate, click Execute.
```
{
  "username": "you@youremailaddress.com",
  "email": "you@youremailaddress.com",
  "password": "yourpassword"
}
```
5. The response will include your now active AuthGroup, a Client with Id and Secret for interaction with this API, and your Account information. Save the Client information as you will need it to obtain tokens to use against this API.

## ACCESS TOKEN EXAMPLE - Code Authorization

* **LOGIN REQUEST** - https://qa.ueauth.io/url_safe_name/auth?
  <br>response_type=code id_token&
  <br>client_id=[CLIENTID]&
  <br>redirect_uri=https://qa.ueauth.io&
  <br>resource=https://qa.ueauth.io/url_safe_name&
  <br>scope=openid core:read email username&
  <br>nonce=123&
  <br>state=123
    * This should allow you to login with a username and password and then redirect to provide a code and id_token in the query parameter of the browser url
    * Notice also that we are requesting both id_token scopes and access_token scopes
    * You follow this with a token request, presented as a curl statement here...

* **TOKEN REQUEST**
    * curl -X 'POST' \
'https://qa.ueauth.io/url_safe_name/token' \
-H 'accept: application/json' \
-H 'Content-Type: application/x-www-form-urlencoded' \
-d 'client_secret=[CLIENTSECRET]&
<br>redirect_uri=https://qa.ueauth.io &
<br>code=[CODERECIEVED]&
<br>client_id=[CLIENTID]&
<br>grant_type=authorization_code'
    * This should respond with an access_token and your id_token

# Getting Started Locally

You can do all of the above steps locally, replacing qa.ueauth.io with localhost:3000, once you have setup the project:
https://github.com/UnitedEffects/ueauth/wiki/Developer-Info#running-the-service