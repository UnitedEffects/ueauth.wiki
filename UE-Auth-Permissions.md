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

UE Auth is an identity and access management system which includes the ability to manage permissions. As such, UE Auth uses its own features to manage access to itself.

Permissions are a simple coupling of a “target” to an “action” with or without resource ownership. Targets and actions can be anything required for the product in question. Permissions are stored internally to UE Auth as an object but often utilized as an encoded magic string to reduce the amount of information being transferred.  As an example, the below object would be coded as “users::update:own”.

```
  {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "coded": "string",
    "product": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "createdAt": "2021-10-14T20:47:32.706Z",
    "createdBy": "string",
    "target": "users",
    "action": "update",
    "ownershipRequired": true,
    "description": "string"
  }
```

In the above example, if the ownership flag was false, the coding would simply be “users::update”.

Any UI presenting permissions to the user is encouraged to utilize the description fields to clearly articulate what each permission does and make them easy to work with. That said, this documentation is specific to the backend and will discuss the concepts from a REST API perspective. 

For UE Auth specifically, a number of targets and actions have been defined. Please note that this approach in no way defines how you might define targets and actions for a different product for which UE Auth is managing access.

For all established targets, 4 possible actions have been defined: **read, update, create, and delete**.

For the purposes of UE Auth, these actions correspond with REST methods (GET, PUT/PATCH, POST, DELETE) to determine access to the API and then may be used further downstream in a request for additional data access controls.

## UE Auth Targets and Actions

The following chart explains each target and how the ownership flag effects the permission. To see explicitly which endpoint is covered by which target, you can simply view the code in routes here: 

* https://github.com/UnitedEffects/ueauth/blob/master/src/routes/access.js
* https://github.com/UnitedEffects/ueauth/blob/master/src/routes/identity.js

The m.access() middleware function explicitly defines a target to couple to the endpoint. When you see multiple arguments, those targets are processed in a pattern of first, then first-second, and so on. So the targets associated to a permission with m.access(‘user’, ‘organization’) are ‘user’ and then ‘user-organization’.

| Target                         | Available Actions (CRUD)     | Details                                                                                                                                                                                                                                                                                                                                                                                 | Ownership Impact                                                                                                            |
| ------------------------------ | ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| group                          | update, read, delete         | CRUD operations on AuthGroups. Note that Create is an action reserved for the service admin (ROOT) or is simply opened to the public by setting the environment variable OPEN\_GROUP\_REG to true.                                                                                                                                                                                      | Limits actions to groups to which the requesting party is a member.                                                         |
| group-keys                     | read                         | This is a field level permission allowing the holder to see the config.keys of an Auth Group                                                                                                                                                                                                                                                                                            | This permission only exists with the ownership set to true. It must be your own Auth Group or you must be a “root” user.    |
| accounts                       | create, update, read, delete | CRUD operation on accounts. Create permission is only required if the AuthGroup is locked. This permission also allows a user to see all organizations they have been added to, accept terms of access from organizations, or delete themselves from organizations.                                                                                                                     | Ownership generally means the request can only be carried out by the account owner.                                         |
| accounts-organization          | update, read, delete         | This permission allows someone to take actions against an account that is part of an organization. Specifically, they can search for accounts in the AuthGroup to potentially add to the organization, add an account to the organization, read the account information of someone in the organization, see all accounts in an organization, or remove an account from an organization. | Ownership means the person taking action must be part of the organization specified.                                        |
| userAccess                     | read                         | This permission allows a user to query another user’s access (orgs, domains, roles, permission)                                                                                                                                                                                                                                                                                         | Query would be limited to the requesting party                                                                              |
| clients                        | read, delete                 | These are not the OIDC /reg endpoints, but rather, limited side access to clients within an AuthGroup. The permission allows a user to see those clients or potentially delete one.                                                                                                                                                                                                     | Caller would have to be the client itself, i.e. a client with a client\_credential token. Limited to reading.               |
| operations                     | create                       | Operations are a general admin function using the POST (create) method. They allow things like the group rotating its OIDC keys, a user being asked to verify their account, or a client rotating its client\_secret or registration\_access\_token.                                                                                                                                    | N/A                                                                                                                         |
| operations-reset-user-password | create                       | The specific operation of being able to trigger a password reset for a user – the result is a notification to that user’s email.                                                                                                                                                                                                                                                        | N/A                                                                                                                         |
| operations-user                | create                       | The specific operation against a user to verify\_account, password\_reset, or generate\_password (replacing the old password)                                                                                                                                                                                                                                                           | Caller must be the user in question.                                                                                        |
| operations-client              | create                       | The specific operation against a client to rotate\_secret or rotate\_registration\_access\_token                                                                                                                                                                                                                                                                                        | Caller must be the client in question.                                                                                      |
| operations-user-organization   | create                       | The same as “operations-user” but within the context of an organization.                                                                                                                                                                                                                                                                                                                | Caller must belong to the organization but does not have to be the user in question.                                        |
| initialAccessToken             | create                       | Ability to create initialAccessTokens for a variety of reasons, most notably to create new Clients.                                                                                                                                                                                                                                                                                     | N/A                                                                                                                         |
| organizations                  | create, update, read, delete | This permission allows interaction with organizations in general. All CRUD operations, defining access to a user in the organization, and viewing users in an organization                                                                                                                                                                                                              | You must belong to the organization specified.                                                                              |
| organizations-limited          | update                       | A permission to ensure even if it is your organization, you cannot update certain fields such as the associatedProducts.                                                                                                                                                                                                                                                                | You must belong to this organization – this target::action combo only comes with the ownership required.                    |
| orgUserProfile                 | create, update, read, delete | A permission to create and manage organization owned profiles associated to accounts. These are not the same as secured profiles and are administrated by the organization in partnership with the account holder.                                                                                                                                                                      | You must belong to the organization when ownership is required.                                                             |
| domains                        | create, update, read, delete | All CRUD operations of domains within the context of an organization.                                                                                                                                                                                                                                                                                                                   | You must belong to the organization the domain is associated to but do not have to be part of the specific domain.          |
| domains-limited                | update, read, delete         | Same as “domains” but limits access to ensure you actually belong to the domain in question. This permission only exists with ownership enforced.                                                                                                                                                                                                                                       | You must belong to the domain to make the request.                                                                          |
| products                       | create, update, read, delete | All CRUD operations for products within the context of an AuthGroup.                                                                                                                                                                                                                                                                                                                    | You must be associated to the product by belonging to a domain that has the product associated.                             |
| notification                   | create, update, read, delete | All CRUD operations for notifications which will be sent via the Notification Plugin to a user. This permission allows for all CRUD and the processing of existing unsent notifications.                                                                                                                                                                                                | It must be a notification you created.                                                                                      |
| roles                          | create, update, read, delete | All CRUD operations for roles either solely in the context of the product, or “custom roles” in the context of both the product and an organization. Custom roles have their own API endpoints.                                                                                                                                                                                         | You are limited to custom role endpoints that reference an organization and you must belong to the organization referenced. |
| permissions                    | create, read, delete         | Permissions can be created, read or deleted. No updates are allowed. The “Permissions” permission allows you to manage them within the context of a product.                                                                                                                                                                                                                            | You must be associated to the product these permissions are from by belonging to a domain that has the product associated.  |

## Root Only Targets

The Root AuthGroup is the first AuthGroup created by the owner of the UE Auth service itself. For all SaaS implementations of UE Auth, the owner of the service and the Root AuthGroup is United Effects LLC. The Root AuthGroup has special privileges which extend beyond the normal AuthGroup permissions defined below. If you are setting up your own instance of this service, you will be the owner of your UE Auth Root AuthGroup. *[reference: developer info](https://github.com/UnitedEffects/ueauth/wiki/Developer-Info#the-root-account)*

In addition to the permissions above, there is a target called "Plugins" with available actions "Create, Read". Permissions for this target are not included in the product definition created for an authGroup and access is limited to those users in the Root AuthGroup (created when the service is first initialized). This is also true of the permission "group::create" when "OPEN_GROUP_REG" is false.

## Auto Generated Roles and Permissions

Every time you create an AuthGroup, two products are auto generated and associated to that AuthGroup. As an example, let's assume we create an AuthGroup called “Sage Industries”. The two products are:

* Sage Industries – AuthGroup Admin Portal
* Sage Industries – Organization Admin Portal

The AuthGroup Admin Portal has all of the permissions mentioned above in the chart auto generated and associated to the portal. The Organization Admin Portal has a subset generated that excludes things like group, some operations, and so on.
Each product then has roles auto generated with associated permissions as follows:

```
{
  "groupAdminPortal": [
      {
        "role": "Admin",
        "permissions": ["group::update:own", "group::read:own", "accounts::create", "accounts::update", "accounts::read", "accounts::delete", "accounts-organization::read", "clients::create", "clients::read", "clients::update", "clients::delete", "operations::create", "initialAccessToken::create", "notification::create", "notification::read", "notification::update", "notification::delete", "organizations::create", "organizations::delete", "organizations::update", "organizations::read", "products::create", "products::delete", "products::read", "products::update", "domains::create", "domains::delete", "domains::update", "domains::read", "roles::create", "roles::read", "roles::update", "roles::delete", "permissions::create", "permissions::delete", "permissions::read", "userAccess::create", "userAccess::update", "userAccess::read", "userAccess::delete" ]
      },
      {
        "role": "OrganizationAdmin",
        "permissions": ["accounts::create:own", "accounts::update:own", "accounts-organization::read:own", "accounts-organization::update:own", "accounts::delete:own", "notification::create", "notification::read:own", "notification::update:own", "notification::delete:own", "organizations-limited::update:own", "organizations::read:own", "products::read:own", "domains::create:own", "domains::delete:own", "domains::update:own", "domains::read:own", "roles::create:own", "roles::read:own", "roles::update:own", "roles::delete:own", "permissions::read:own", "userAccess::update:own", "accounts-organization::delete:own", "operations-user-organization::create:own" ]
      }
  ],
  "orgAdminPortal": [
      {
        "role": "OrganizationAdmin",
        "permissions": ["accounts::create:own", "accounts::update:own", "accounts-organization::read:own", "accounts-organization::update:own","accounts::delete:own", "notification::create", "notification::read:own", "notification::update:own", "notification::delete:own", "organizations-limited::update:own", "organizations::read:own", "products::read:own", "domains::create:own", "domains::delete:own", "domains::update:own", "domains::read:own", "roles::create:own", "roles::read:own", "roles::update:own", "roles::delete:own", "permissions::read:own", "userAccess::update:own", "accounts-organization::delete:own", "operations-user-organization::create:own" ]
      }
  ]
}
```
* You can find the actual auto generation JSON here: https://github.com/UnitedEffects/ueauth/blob/master/init/roles.json

Finally, an internal access Organization is auto generated with an associated Domain. Both products are associated to the Organization and Domain.

* Sage Industries – Organization
* Sage Industries – Primary Domain

Once this is done, the AuthGroup owner (person creating the group) is associated to the “Sage Industries – Organization”, “Sage Industries – Primary Domain” and the “AuthGroup Admin Portal Admin Role”. This process is what allows the owner to control the AuthGroup.

The purpose of the Organization Admin Portal and associated OrganizationAdmin role is to empower users as administrators of an organization without any context, visibility, or access to the larger functionality of the AuthGroup.

For example, if Sage Industries brings on a customer called Acme Rockets, the Sage Industries AuthGroup Portal Admin would take the following steps:

1. Create an Organization of type Customer called Acme Rockets
    * This will auto create a domain under Acme Rockets called “Acme Rockets – Administrative Domain”
2. Associate the Organization Admin Portal product to Acme Rockets
    * This will auto associate the product to the Administrative Domain as well
3. Create an organization user with a unique email address – jane@acmerockets.com
4. Apply the Administrative Domain and the Organization Admin Portal OrganizationAdmin Role to jane@acmerockets.com

When Jane can now obtain tokens to UE Auth to manage her Organization’s users, but will not have access to anything other than those resources associated to her Organization. 

Periodically, the core permissions for these products will change. A version file in the repo hard codes the current version. If the existing data does not match the current version, an update will be required but not auto initiated. Instead, each AuthGroup can check for and initiate the update on their own individually using the REST API. You’ll find these endpoints under the “General Functional” section of the API documentation.

## Permissions in Tokens as Claims

When a user is provided access and assigned permissions through a role, those permissions can be requested to come along with the token issued to the user. To request any access specific data with the token, use the following scopes:

* access - all organizations, domains, products, roles and permissions attributed to the user
* access:group - only the group information associated to the user, membership and/or ownership
* access:organizations - only the organizations attributed to the user
* access:domains - only the domains associated to the user
* access:products - only the products associated to the user
* access:roles - only the roles associated to the user
* access:permissions - only the permissions associated to the user

In a token, the above scopes determine which of the below corresponding claims are populated:

* x-access-group
* x-access-organizations
* x-access-domains
* x-access-products
* x-access-roles
* x-access-permissions

Where the "access" scope alone will return all of those claims.

If the total data representing a user's access exceeds a limit set in the configuration (ACCESS_OBJECT_SIZE_LIMIT), currently defaulted to 4KB in the code and set to 8KB in the demo environment, the data is not populated and instead a new claim called "x-access-url" is added to the token with a URL link to the API to query the permissions. The token itself will allow that request.

See full API documentation here: https://qa.ueauth.io/api

Copyright (c) 2021 [United Effects LLC](https://unitedeffects.com), all rights reserved.