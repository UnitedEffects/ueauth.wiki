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
* [FAQ & Tips](https://github.com/UnitedEffects/ueauth/wiki/FAQ-and-Tips)

UE Auth uses the plugin system to enable MFA via transaction challenges. The code allows for multiple providers to be added over time as long as they respect the interface. Currently, there are two possible providers:

1. http-proxy: A generic proxy system that passes all request to an external service (not provided by United Effects) that manages the various elements of binding user devices to accounts, issuing device challenges, revoking devices, and providing installation and setup instructions.
2. [privakey](https://privakey.com): Privakey has partnered with United Effects to enable their solution as a provider. Their API has been adapted through the challenge interface and is available throughout UE Auth. [Privakey](https://privakey.com) as a provider allows each Auth Group to create their own privakey cloud account and configure UE Auth to use that account, enabling a more customized MFA experience per Auth Group platform instance. Privakey key represents unique user pools through what they call an "App Space", which correlates one-to-one with the concept of an Auth Group. When signing up with Privakey, you can create multiple App Spaces, but you must pick one to represent the unique user pool of your Auth Group. Additionally, Privakey allows for the possibility of each Auth Group to create their own branded version of the AuthWallet mobile app used, though this feature is not provided by the UE Auth repository in any way. You can read more about Privakey with the following links:
	* https://privakey.com
	* https://docs.privakey.com/reference
	* https://tech.privakey.com/cloudAdoption

This approach allows UE Auth to add additional provider options over time.

## Assumptions Before you Begin

* You are working with the UE Auth code and/or are interacting with the API
* You have Root Auth Group access to enable global settings if those settings are not enabled already
* If you do not have Root access but global settings are enabled, then you have admin permissions for your Auth Group to change those settings
* The instructions provided here are specific to the API and assume all interaction is through http requests. If you are attempting to enable MFA in the commercial product [UE Core provided by United Effects](https://unitedeffects.com), this guide may be helpful but does not provide any details regarding that user experience. Please [contact United Effects directly](mailto:team@unitedeffects.com) for instructions. 

## Getting Started

In order to utilize MFA the following high level steps must be taken. This guide will walk through each of the subsequent sections:

1. **Notifications**: The MFA plugin requires that the notifications plugin be enabled and active globally
2. **Global Setup**: Enable the global MFA plugin and select which provider(s) the Auth Groups will be able to utilize
3. **Auth Group Setup**: Ensure the notifications are enabled and then enable the mfaChallenge option on an Auth Group. Choose whether or not Auth Group Accounts must use MFA or have an option to opt-in

### Notifications (root required)

You can read about how the notifications plugin works and how to enable it here: [Notification Plugin](https://github.com/UnitedEffects/ueauth/wiki/Notification-Plugin)
 
### Global Setup (root required)

To enable MFA challenges you must use the Plugin API endpoint: POST /api/plugins/global/mfa-challenge. You can see this API documented here on our [Demo Site](https://qa.ueauth.io/api#tag/Plugins/paths/~1api~1plugins~1global~1mfa-challenge/post).

The request will be slightly different depending on the provider. In all instances, the currentVersion must be the version of the plugin object that exists at the time of the update. It will increment with each post. You can see the current version using this API: [GET LATEST PLUGIN SETTINGS](https://qa.ueauth.io/api#operation/getLatestPluginOptions)

#### Privakey

Because the majority of the configuration for the privakey provider is at the Auth Group level and the privakey API is hardcoded, this is a rather straight forward POST.

```json
{
  "enabled": true,
  "currentVersion": 1,
  "type": "privakey"
}
```
#### Http-proxy

With the proxy configuration, more data is required to enable the integration. Each field is described in the API documentation [linked above](https://qa.ueauth.io/api#tag/Plugins/paths/~1api~1plugins~1global~1mfa-challenge/post). The specifics of the api paths required are covered below in the Challenge Interface section.

```json
{
  "enabled": true,
  "currentVersion": 1,
  "type": "http-proxy",
  "api": {
    "domain": "https://yourproxyendpoint.com",
    "challenge": "/challenge/path",
    "validate": "/validate/path",
    "bind": "/bind/path",
    "devices": "/devices/path",
    "revoke": "/revoke/path"
  },
  "proxyEnableScreen": "https://example.com/complete/setup",
  "proxyEnableScreenButtonText": "Click Me for Setup",
  "proxyEnableInstructions": "Do this first - Do this next - Click the button to proceed"
}
```


### Auth Group Setup

Once enabled globally, Auth Groups can now enable MFA for themselves. If more than one provider is defined globally, it is possible for Auth Groups to implement different MFA providers. In other words, Auth Group A may have 'privakey' while Auth Group B may have 'http-proxy'. For simplicity, we recommend you only implement a single provider globally and this is how our commercial implementation works today.

The MFA challenge configuration of the Auth Group can be found within the config property: authGroup.config.mfaChalleng. For an example of the full Auth Group object, you can look at the response object of the [GET /api/group/{id} endpoint here](https://qa.ueauth.io/api#tag/Auth-Groups/paths/~1api~1group~1{id}/get). Expand the config property and you should see mfaChallenge.


```javascript
{
	...restOfAuthGroup,
	"config": {
		...restOfConfig,
		"mfaChallenge": {
			"enable": true,
			"required": false,
			"type": "http-proxy",
			"meta": { }
		}
	}
}
```

As with the global setup, you must choose a provider and the resulting data required is a little different depending on the provider. Additionally, because this is an update to the Auth Group object, you would use the [PATCH /api/group/{id} endpoint](https://qa.ueauth.io/api#tag/Auth-Groups/paths/~1api~1group~1{id}/patch) which utilizes JSON Patch schema.

#### Privakey Patch Request

Before enabling Privakey on the Auth Group, you must [register for a cloud account here](https://signup.privakey.com/) and create an App Space that represents your Auth Group. When creating the App Space, you will need to configure a callback URL. This will be the endpoing that Privakey makes requests to on your instance of UE Auth to notify you of selections by the user when challenged. The callback url endpint you must use is: https://YOURDOMAIN.com/api/{your-auth-group-id}/mfa/callback

You can read about the [callback endpoint here](https://qa.ueauth.io/api#operation/mfaCallback).

Upon configuring your account, you will also be provided with a Client Id and Secret that allows for credentialed requests to your App Space. You will need them when conifiguring your Auth Group.

Next, make the below PATCH request to configure your Auth Group.

```json
[
  {
    "op": "replace",
    "path": "/config/mfaChallenge",
    "value": {
		"enable": true,
		"required": false,
		"type":"privakey",
		"meta": {
			"privakeyClient":"Your-Cloud-Privakey-AppSpace-Client-Id",
			"privakeySecret":"Your-Cloud-Privakey-AppSpace-Secret"
		}
	}
  }
]
```

**NOTE**: The meta object is used to capture the App Space credentials required for the Privakey provider integration.

#### Http-proxy Patch Request

```json
[
  {
    "op": "replace",
    "path": "/config/mfaChallenge",
    "value": {
		"enable": true,
		"required": false,
		"type":"http-proxy"
	}
  }
]
```

#### Enforcement

You'll notice that in both example requests, there is a property called "required". When set to false, users may opt-in with MFA and will be able to log into products even if they do not have MFA enabled. If set to true, this will force every user through an MFA onboarding on their first login attempt to any product (i.e. oidc /auth request against a registered client).

## User Enablement and Flows

Depending on whether or not the Auth Group is forcing MFA, users can either opt-in or be forced through setup on their next login.

### Opt-In & Recovery

There are two ways to enable MFA for a user account.

1. Use the MFA Recovery Wizard - /{group}/recover-mfa
2. Build an experience using the [MFA Challenge API](https://qa.ueauth.io/api#tag/MFA-Challenge)

**Note** that in the below details, you are never directly enabling mfa on the Account object with an API call. That said, this is possible, though it would not actually bind the user in any way and they'd still need to go through an MFA binding flow such as the one provided by the MFA Recovery Wizard. Nevertheless, either for debugging or other reasons, you may need to update the Account directly. This would require Root level permissions if the account is not your own and uses a PATCH. [PATCH /api/{group}/account/{id}](https://qa.ueauth.io/api#operation/patchAccount):

```json
[
	{
		"op": "replace",
		"path": "/mfa",
		"value": {
			"enabled":true
		}
	}
]
```

#### Wizard

The MFA Recovery Wizard is a central experience built into UE Auth that follows this diagram.

![Flow Diagram of MFA Recover Wizard](https://info.unitedeffects.com/docs/mfaRecoverWizard.png)

#### API Centric

In order to facilitate opt-in to MFA for a user through a different experience, you will need to implement something similar to the flow above using the MFA API. This includes generateing a STATE value that is represented throughout the flow, something UE Auth does automatically in the Wizard. In the flow diagram image, those steps that are colored <span sytle="color: blue">BLUE</span> must be handled in whatever UX you design. They are lettered so as to allow references below:

* **A** - Basic Auth username and password to [POST /api/{group}/instructions](https://qa.ueauth.io/api#operation/mfaInstructions)
```javascript
// Request:
{
	"state":"YOUR_GENERATED_STRING_REPRESENTING_A_UNIQUE_VALUE_SPECIFIC_TO_THIS_INTERACTION"
}
````
```javascript
// Response assuming user was previously enabled:
{
	"token":"A_ONETIME_ACCESS_TOKEN_TO_VERIFY_IDENTITY",
	"url":"https://YOURDOMAIN.com/api/{group}/safe-recover",
	"requestInstructions":"what to do next. this is for you the implementor."
}
````
* **B** - You must ask the user how they will identify themselves because this flow will destroy an existing MFA binding. Alternatively, you could enforce a single approach such as email for all interactions.
* **C** - Bearer with previously gained token to [POST /api/{group}/safe-recover](https://qa.ueauth.io/api#operation/mfaSafeRecovery)
```javascript
// Reqeust assuming user picked device:
{
	"selection":"device",
	"state":"YOUR_GENERATED_STRING_REPRESENTING_A_UNIQUE_VALUE_SPECIFIC_TO_THIS_INTERACTION"
}
```
```javascript
// Resposne assuming provider is privakey
{
	"selection":"device",
	"id":"provider key returned",
	"provider":"privakey",
	"response": { privakeyrequestresponse: {} }
}
```
* **D** - With step C, you must wait for the user to either retrieve the emailed code and provide it to the interface or to complete approval on the device. You should instruct the user to not click "proceed" until they have completed this step. You will then proceed with your second call to [POST /api/{group}/instructions](https://qa.ueauth.io/api#operation/mfaInstructions)
```javascript
// Request assuming above selection was device: keep in mind that if email was selected, you'd also send "code"
{
	"state":"YOUR_GENERATED_STRING_REPRESENTING_A_UNIQUE_VALUE_SPECIFIC_TO_THIS_INTERACTION",
	"method":"device",
	"providerKey":"id from previous call"
}
```
* **E** - The final instruction request (or the first if the user was not previously MFA enabled) will respond as follows after validating the identity interaction. You should display this on the screen in some way to help the user register their device and bind themselves. **At this point, if the user had a device previously registered, it has been revoked**
```javascript
// Response
{
	"instructions":["line by line", "instructions", "to be displayed", "each index is another line"],
	"setupScreen":"https://uritoyoursetupscreenifthisishttpproxy.com",
	"setupScreenButtonText":"Text to use for the setupScreen button",
	"qrCode":"protocol://infortoencodeintoaqrcode - if using privakey or if your bind request returned a qrCode",
	"warnings":[{ "message": "Array of warnings if something strange happened such as an inability to revoke previous devices" }]
}
```


### Enforced

If you have selected to enforce MFA for the Auth Group, optional onboarding is not necassary. The login screen will recognize that user has not enrolled and move them into a similar flow as above to provide the user with appropriate instructions. At this point the login screen will provide a button to go back and login now that MFA has been enabled. Everything from that point is behind the scenes in terms of managing the actual MFA challenge and login; however, here is the flow for reference:

![Login Interaction Diagram](https://info.unitedeffects.com/docs/loginflow.png)

* **A**: On this step, its worth noting that UE Auth will attempt to validate the incoming callback to ensure it is valid. Once validated, the record is persisted within the UE Auth database for a period of 10 minutes (TTL).
* **B**: While waiting for the approval, the login screen is polling the [MFA Challenge API - GET /api/{group}/mfa/{providerKey}/account/{accountId}/interaction/{uid}/status](https://qa.ueauth.io/api#operation/mfaStatus).
* **C**: Once confirmed, login continues with the desired OIDC flow - in this example Code Authorization



## Contributing a Provider

You may want to contribute a new provider through a Pull Request. Here is where in the code you can find the various providers.

![Snapshot of UE Auth code showing where providers for MFA are defined](https://info.unitedeffects.com/docs/CodeView.png)

### The Challenge Interface

The challenge interface that a provider must implement should live in a directory under ./src/api/plugins/challenge/, as the other providers do and must be implemented described.

#### Provider

First you must create the interface of the provider itself. Create a directory under ./src/api/plugins/challenge named after your provider. Then create a javascript file under that directory called "interface.js". Using the code below as a template to populate "interface.js", ensure all of the methods described are represented and define the functionality necassary.

```javascript
// Store me at ./src/api/plugins/challenge/YOURPROVIDERNAME/interface.js

import axios from 'axios'; // It is assumed you will be making requests to the provider, do so with axios
import Boom from '@hapi/boom';
import dal from '../dal';

const config = require('../../../../config');

/**
 * These should be all of the axios based requests required within the functions below
 * @type {{
 * bind: string,
 * devices: string,
 * domain: string,
 * challenge: string,
 * revoke: string,
 * validate: string
 * }}
 */
const API = {
    domain: 'https://primarydomain.com',
    challenge: '/challenge',
    validate: '/request',
    bind: '/bind',
    devices: '/devices/getAll',
    revoke: '/device/revoke'
    // additional as interface functions require...
};

/**
 * If the provider has an app, use something like this to map the links for the instructions
 * @type {{
 * android: string,
 * ios: string
 * }}
 */
const APP_LINKS = {
    android: 'https://play.google.com/store/apps/details?id=com.yourapp',
    ios: 'https://apps.apple.com/us/app/yourapp/'
};

/**
 * If so, you can just ignore it. Its there if you need it.
 * @type {{
 * bindInstructions(*, *): Promise<{instructions: string[], qrCode: string}>,
 * validateRequest(*, *): AxiosPromise<*>, devices(*, *, *): Promise<*[]>,
 * findChallengeAndUpdate(*=, *, *): Promise<*>,
 * bindUser(*, *, *): Promise<{appSpaceName}|{appSpaceGuid}|{sessionToken}|T>,
 * sendChallenge(*, *, *, *): Promise<{provider: string, response: {id}|T, id: *}>,
 * revoke(*, *, *): AxiosPromise<*>
 * }}
 */
const api = {
    /**
     * You must be able to provide instructions in this format.
     * The qrCode return is optional but if you are not using it,
     * make sure your instructions provide enough detail to enable the user.
     * @param provider
     * @param bindData
     * @returns {Promise<{instructions: string[], qrCode: (string|*)}>}
     */
    async bindInstructions(provider, bindData) {
        const instructions = [
            `Download the app, available on <a target='_blank' href='${APP_LINKS.android}'>Google Play</a> and the <a target='_blank' href="${APP_LINKS.ios}">App Store.</a>`,
            'Open the app on your device and ....',
            'When ready, click the button below or follow the equivalent instruction.'
        ];
        return {
            instructions,
            qrCode: bindData.qrCode //one possible source... you may have to construct the code
        };
    },

    /**
     * This is called through the callback of the provider
     * @param provider
     * @param ag <-- AuthGroup
     * @param data
     * @returns {Promise<*>}
     */
    async findChallengeAndUpdate(provider, ag, data) {
        /**
         * You must validate that somewhere in your data object you have the uid and accountId
         * You must ensure there is an identifier you can use as the providerKey
         * Finally, you must ensure that you have a selection from the user
         * that you can map to a "state" = "approved" or "denied
         *
         * These are just examples as your data object may look diferent
         */
        if(!data.id) throw Boom.badRequest('No ID is provided');
        if(!data.uid) throw Boom.badRequest('Need the UID');
        if(!data.accountId) throw Boom.badRequest('Need the AccountId');
        if(!data.selection) throw Boom.badRequest('No action by user');
        const id = data.id;
        const state = data.selection;
        const uid = data.uid;
        const accountId = data.accountId;

        // You must validate this data. You may need to tweak the provider or data parameters
        const validate = await api.validateRequest(provider, id);
        // Ensure the response matches
        if(validate?.id !== data.id ||
            validate?.uid !== data.uid ||
            validate?.selection !== data.selection) {
            throw Boom.badRequest('Invalid Callback Detected');
        }

        /**
         * Use the Database interface to find and update the internal reference to the selection made
         * @type {{
         * uid,
         * accountId,
         * authGroup,
         * state: (*|string|null),
         * providerKey: (options?: Joi.GuidOptions) => ({selection}|{accountId}|{uid}|{id}|*)
         * }}
         */
        const update = {
            uid,
            accountId,
            providerKey: data.guid,
            authGroup: ag.id,
            state
        };
        return dal.findChallengeAndUpdate(update);
    },

    /**
     * This is how we bind a user to a device
     * @param provider
     * @param authGroup
     * @param account
     * @returns {Promise<any>}
     */
    async bindUser(provider, authGroup, account) {
        const options = {
            url: `${API.domain}${API.bind}`,
            // YOUR PROVIDER REQUEST OPTIONS
        };
        const result = await axios(options);
        if(!result.data) throw Boom.failedDependency('Bind request unsuccessful');
        return result.data;
    },

    /**
     * Your function to send a challenge
     * @param provider
     * @param authGroup
     * @param account
     * @param uid
     * @returns {Promise<{provider: string, response: ({id}|T), id}>}
     */
    async sendChallenge(provider, authGroup, account, uid) {
        // You can use this to construct your callback on the fly
        const callback = `${config.PROTOCOL}://${(authGroup.aliasDnsOIDC) ? authGroup.aliasDnsOIDC : config.SWAGGER}/api/${authGroup.id}/mfa/callback`;

        const options = {
            url: `${API.domain}${API.challenge}`,
            // YOUR PROVIDER AXIOS REQUEST TO CHALLENGE
            data: {
                // MAKE SURE YOU ARE SENDING ACCOUNT AND UID SO YOU CAN VALIDATE ON CALLBACK
                callback,
                meta: {
                    accountId: account.accountId,
                    uid
                }
            }
        };
        const result = await axios(options);
        if(!result?.data?.id) {
            throw Boom.failedDependency('No provider key');
        }
        if(result?.data?.uid !== uid) {
            throw Boom.failedDependency('Mismatch of Interaction ID and MFA transaction');
        }
        if(result?.data?.accountId !== account.accountId) {
            throw Boom.failedDependency('Mismatch of Account ID and MFA transaction');
        }

        // Save a record of the challenge so login can poll for updates
        try {
            await dal.saveChallenge({
                authGroup: authGroup.id,
                providerKey: result.data.id,
                uid,
                accountId: account.accountId,
                state: 'pending'
            });
        } catch (error) {
            // If there is a duplicate entry, move on and ignore
            // Otherwise, throw the error
            if(error.code !== 11000) throw error;
        }

        /**
         * Always return id, provider, and the result
         */
        return {
            id: result.data.id,
            provider: 'provider-name',
            response: result.data
        };
    },

    /**
     * Used to ensure callbacks are correct
     * @param provider
     * @param id
     * @returns {AxiosPromise<any>}
     */
    async validateRequest(provider, id) {
        const options = {
            url: `${API.domain}${API.validate}`,
            // YOUR PROVIDER OPTIONS FOR AXIOS VALIDATE
        };
        return axios(options);
    },
    /**
     * This should return every device registerd to the user
     * @param provider
     * @param authGroup
     * @param account
     * @returns {Promise<*[]>}
     */
    async devices(provider, authGroup, account) {
        const options = {
            url: `${API.domain}${API.devices}`,
            // YOUR AXIOS REQUEST CONFIG TO RETURN DEVICES
        };
        const result = await axios(options);
        if(!result?.data) throw Boom.failedDependency();

        // It is assumed that the response is an array of objects
        // You should make sure that there is an "id" property for each object of the array
        return result.data;
    },

    /**
     * This will revoke a device
     * @param provider
     * @param authGroup
     * @param device
     * @returns {AxiosPromise<any>}
     */
    async revoke (provider, authGroup, device) {
        const options = {
            url: `${API.domain}${API.revoke}`,
            // YOUR AXIOS REQUEST TO REVOKE A DEVICE
        };
        return axios(options);
    }
};

export default api;
```

#### Interface Selector

Next you must update the interface selector function within ./src/api/plugins/challenge/challenge.js to account for your new provider. Update the code as follows:

```javascript
import privakey from './privakey/interface';
import httpProxy from './http-proxy/interface';
// ADD A REFERENCE TO YOUR PROVIDER
import yourProvider from './your-provider/interface';

const config = require('../../../config');

async function interfaceSelector(ag, global) {
	let settings;
	if(!global) {
		settings = await plugins.getLatestPluginOptions();
	} else settings = JSON.parse(JSON.stringify(global));
	if(ag?.config?.mfaChallenge?.enable === true &&
		settings?.mfaChallenge?.enabled === true) {
		const provider = settings.mfaChallenge.providers.filter((p) => {
			return (p.type === ag.config.mfaChallenge.type);
		});
		if(!provider.length) throw Boom.failedDependency('An AG mfa provider is specified that is not supported');
		switch (provider[0].type.toLowerCase()) {
		case 'http-proxy':
			return { pInterface: httpProxy, provider: provider[0] };
		case 'privakey':
			return { pInterface: privakey, provider: provider[0] };
		// ADD THE FOLLOWING TO THE SWITCH
		case 'your-provider':
			return { pInterface: yourProvider, provider: provider[0]};
		default:
			throw Boom.failedDependency('MFA configuration is currently unhandled - contact the Platform Admin');
		}
	}
	return undefined;
}
```

#### DB and API Enums

Lastly, you'll need to make it possible to choose this provider as a global option and per Auth Group.

1. Update ./src/api/plugins/model.js to include 'your-provider' (or however you want it referenced) to the mfaChallenge.providers[{type}] enum on the db model
2. Update ./src/api/authGroup/model.js to include 'your-provider' (must match step 1) to the config.mfaChallenge.type enum on the db model
	* You do not need to model anything you may store in mfaChallenge.meta. Instead, if there is a dependency, provide documentation to be added to the repo or ensure the description of the API (next step) includes the details
3. Update ./swagger.yaml objects to include the enum and possible descriptions or qualifiers:
	* writeMfaChallenge Object to update global plugin API
	* agConfigOptions Object under mfaChallenge to update Auth Group API. Note that the descriptor of meta provides context if additional info is required.

#### Test and Pull Request

Once you have implemented the changes, please include any additional unit tests necessary and submit a pull request.