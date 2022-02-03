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

UE Auth can be configured through one of three possible inputs.

* Environment Variables
* Local .env/ JSON files
* Defaults on the ./src/config.js file

# The Config File

The config file loads configurations by attempting to load environment variables, the .env JSON value, or the default hardcoded local value, in that order.

* process.env.CONFIG_VALUE || .env.CONFIG_VALUE || 'CONFIG_VALUE'

The code at the top of the file attempts to load the JSON to read from the .env folder if it is available. The repository includes a .env_ci folder with placeholders so that there is something to load if the operator has not created a .env folder yet. This is a fallback so that tests have something to fall back on during CI when environment variables have not been loaded or the process is not running yet.

```javascript
const fs = require('fs');
const env = process.env.NODE_ENV || 'dev';
const dir = (fs.existsSync('./.env')) ? '.env' : '.env_ci';
const envVars = require(`../${dir}/env.${env}`);
```

Below that, you can see each configuration the system relies upon. For simplicity, we will just link to the file from here:
https://github.com/UnitedEffects/ueauth/blob/master/src/config.js

If you implement a CI solution (this repo uses GitHub Actions) you should define secrets for some of these configurations when passing them as environment variables.

# Serverless.yaml

The ./serverless.yaml file mirrors the configuration file so that the serverless framework can assign environment variable values to the runtime upon deployment as a lambda function.
https://github.com/UnitedEffects/ueauth/blob/master/serverless.yaml

# Docker

This repository does not provide a docker-compose file or any scripts to account for the necessary environment variables to set the configuration. You will need to environment variables either manually, through docker-compose, or through your orchestration CI process.
