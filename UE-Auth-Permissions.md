Permissions are a simple coupling of a “target” to an “action” with or without resource ownership. Targets and actions can be anything required for the product in question. Permissions are stored internally to UE Auth as an object but often utilized as an encoded magic string to reduce the amount of information being transferred.  As an example, the below object would be coded as “users::update:own”.

```
  {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "coded": "string",
    "product": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "createdAt": "2021-10-14T20:47:32.706Z",
    "createdBy": "string",
    "target": "user",
    "action": "write",
    "ownershipRequired": false,
    "description": "string"
  }
```

In the above example, if the ownership flag was false, the coding would simply be “users::update”.

Any UI presenting permissions to the user is encouraged to utilize the description fields to clearly articulate what each permission does and make them easy to work with, that said, this documentation is specific to the backend and will discuss the concepts from a REST API perspective. 

For UE Auth specifically, a number of targets and actions have been defined. Please note that this approach in no way defines how you might define targets and actions for a different product for which UE Auth is managing access.

For all established targets, 4 possible actions have been defined: read, update, create, and delete. For the purposes of UE Auth, these actions correspond with REST methods (GET, PUT/PATCH, POST, DELETE) to determine access to the API and then may be used further downstream in a request for additional data access controls.

The following chart explains each target and how the ownership flag effects the permission. To see explicitly which endpoint is covered by which target, you can simply view the code in routes here: 

* https://github.com/UnitedEffects/ueauth/blob/master/src/routes/access.js
* https://github.com/UnitedEffects/ueauth/blob/master/src/routes/identity.js

The m.access() middleware function explicitly defines a target to couple to the endpoint.

| Target                         | Details   | Ownership | Actions |
| ------------------------------ | --------- | --------- | ------- |
| group                          |           |           |         |
| accounts                       |           |           |         |
| accounts-organization          |           |           |         |
| userAccess                     |           |           |         |
| clients                        |           |           |         |
| operations                     |           |           |         |
| operations-reset-user-password |           |           |         |
| operations-user                |           |           |         |
| operations-client              |           |           |         |
| operations-user-organization   |           |           |         |
| initialAccessToken             |           |           |         |
| organizations                  |           |           |         |
| domains                        |           |           |         |
| domains-limited                |           |           |         |
| products                       |           |           |         |
| notification                   |           |           |         |
| roles                          |           |           |         |
| permissions                    |           |           |         |
