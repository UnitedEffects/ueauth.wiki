# The Root Account

The root group is the super admin for the entire service. Any account in the root group has super admin access to all other accounts. This should only be limited to a small number of service and infrastructure admins. The root group is locked, see below.

# Locked Groups

If you choose to lock your group upon creation, it means that users cannot self-register to the group. This is a good options for B2B organizations and applications where all users must be invited by the admin. In this case, they must be created by you the administrator first. You have several options to provide the now existing user with their credentials:

1. You can simply set a password and notify the user outside of the system of their password
2. (RECOMMENDED) You can activate autoVerify in your config (assuming notifications are enabled) and a verification notification will go to the user where they will both accept the account and set a new password
3. You can manually trigger an account verify flow using the operations/user API which results in the same flow as 2 above
4. You can ask the user to initiate a password reset (assuming notifications are enabled) and a notification will go to the user which will functionally give them their credentials through the password reset flow
5. You can manually trigger a password reset flow using the operations/user API which results in the same flow as 4 above

## NOTE
**As a time savings step, users can be created without having to define passwords for them using the generatePassword=true property on the Account create API.**

# Running the Service

This implementation is built with MongoDB as a dependency. For development purposes, I suggest you use docker for a quick test instance as follows:

## DB
* docker run -p 27017:27017 mongo

## Service - first run local
* cp .env_ci to .env
    * Do not update .env_ci directly
    * Copy .env_ci to .env
    * Update the json files pertaining to your desired deployment or NODE_ENV configuration
    * Add new deployment/env configurations as desired using the naming "env.NODE_ENV_NAME.json"
* within .env/env.dev.json, set the following
    * ALLOW_ROOT_CREATION = true
    * ROOT_EMAIL = you@yourdomain.com
    * ONE_TIME_PERSONAL_ROOT_CREATION_KEY = YOUR_ONE_TIME_SECRET
    * set other values as you like
* yarn test
* yarn dev
* curl -X POST "http://localhost:3000/api/init" -H  "accept: application/json" -H  "Content-Type: application/json" -d "{\"password\":\"YOURPASSWORD\",\"setupCode\":\"YOUR_ONE_TIME_SECRET\"}"
    * NOTE, this is a one time setup action and is not represented in swagger
    * Copy the resulting AuthGroup, Account, and Client data for future use
* within .env/env.dev.json set the following and redeploy
    * ALLOW_ROOT_CREATION = false
    * ONE_TIME_PERSONAL_ROOT_CREATION_KEY = ""
* YOU HAVE JUST CREATED THE ROOT SUPER ADMIN ACCOUNT
* http://localhost:3000/root/.well-known/openid-configuration
* YOU MUST DO THIS IN ANY NEW DEPLOYED ENVIRONMENT AS WELL
    
## Service - all subsequent usage

* Documentation here: http://localhost:3000/api
* Swagger here: http://localhost:3000/swagger
* create an authGroup of your choice (i.e. testGroup) POST http://localhost:3000/api/group
    * make note of the initialAccessToken (IAT)
* Using the IAT as a bearer token, create an account for this authGroup to activate POST http://localhost:3000/api/testGroup/account
* Make note of the returned data, this is your active AuthGroup, Account and UEAuth Client data
* New users will simply create accounts and only see their account information
* http://localhost:3000/testGroup/.well-known/openid-configuration

### NOTE

Once an AuthGroup is established, you can actually go to documentation and swagger pages specific to that AuthGroup by inserting the group int he url as follows:
* http://localhost:3000/{group}/swagger
* http://localhost:3000/{group}/api
Doing so also allows you to use the swagger ui built-in OIDC Code Authorization flow.
    