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

# Running the Service

UE Auth is built with MongoDB as a dependency. For development purposes, we suggest you use docker for a quick test instance as follows:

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

## Lambda Deployment Options

UE Auth is designed to operate either as a Lambda Function or as a standalone Docker service. It should be noted that as a lambda function, there are no async operations that persist beyond a response from the function. The primary impact of this is with the console event emitter functionality, which defines and writes to standard out all system events as defined by the [config.EVENT_EMMITER](https://github.com/UnitedEffects/ueauth/blob/master/src/config.js) configuration. When operating as a lambda function, it is possible that events may not be written to standard out as they occur if the service responds quickly and ends the session. In the future, an approach using Lambda Layers will be provided to allow for all events to be emitted without an impact to performance; however, for now, it is recommended that UE Auth only be used as a Lambda function in the following scenarios:

* Non-production development and hosting
* Internal usage without data audit requirements
* Production usage without data audit requirements

If you wish to manually deploy UE Auth as a Lambda function, you can do so using the following approach.

* Ensure you have your .env correctly configured. Let's assume we want to deploy a QA instance which pertains to json file env.qa.json
* Ensure that [Serverless](https://serverless.com/) is installed and configured to deploy to aws for your account
    * Note: serverless is installed as a dev dependency for the project, so you can also simply set your appropriate environment variables and use this install
* yarn deploy --stage=qa
    * Or set stage to any other .env supported environment such as 'dev' or 'production' 

If you wish to deploy using Docker, there is a Dockerfile included in the repo. You'll just need to performa "docker build" and then push the image to your preferred registry.

Copyright (c) 2021 [United Effects LLC](https://unitedeffects.com), all rights reserved.
    