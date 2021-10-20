## Contents

* [UE Auth](https://github.com/UnitedEffects/ueauth/wiki)
* [Overview](https://github.com/UnitedEffects/ueauth/wiki/Overview)
* [Getting Started](https://github.com/UnitedEffects/ueauth/wiki/Getting-Started)
* [Local Setup](https://github.com/UnitedEffects/ueauth/wiki/Local-Setup)
* [Specifications](https://github.com/UnitedEffects/ueauth/wiki/Specifications)
* [System Configuration](https://github.com/UnitedEffects/ueauth/wiki/System-Configuration)
* [AuthGroup Configuration](https://github.com/UnitedEffects/ueauth/wiki/AuthGroup-Configuration)
* [Notification Plugin](https://github.com/UnitedEffects/ueauth/wiki/Notification-Plugin)
* [FAQ & Tips](https://github.com/UnitedEffects/ueauth/wiki/FAQ-and-Tips)

# Overview of Concepts

* **AuthGroup** - An AuthGroup is a pool of uniquely identified users. AuthGroups can be private, requiring admins to add users, or public, allowing users to simply self-register. It is also possible to make the AuthGroup public but add further restrictions at an Organization, Domain or Product level. AuthGroups allow configuration of the OIDC authorization solution which users employ for login. Current logins supported include all standard OIDC flows and Magic Links built on OIDC. In the future we will support SAML and MFA. Email based interaction are provided through a notification plugin interface.
* **ROOT AuthGroup** - The Root AuthGroup is a special group of unique users created by the owner of the UE Auth service upon first run before any other data has been entered or persisted. In terms of organization of data, the Root AuthGroup is structured just like any other AuthGroup; however, UE Auth itself treats anyone with membership to the Root AuthGroup as a super user, able to make requests across other AuthGroups. Only a single "ROOT" AuthGroup can ever exist at one time. Creation requires a code which you set yourself in the config of the service. If you are installing and deploying this service yourself, you will be creating the Root AuthGroup before you do anything else. Take care to never add anyone to the Root AuthGroup to whom you do not want to give Super Admin privileges.
* **Accounts** - Accounts in UEAuth consist of an email, username, password, id, and an optional "phone" property which only the Account owner ever sees. Information such as Name, Address, visible contact numbers, or other personal data is not persisted here by design. A secured Profile system is being designed to manage that information for an Account should the user wish.
* **Secured Profile** - (PENDING FUNCTIONALITY) A Secured Profile is personal information about an account holder such as name, email addresses, phone numbers, biographical data, or images, which the Account holder may optionally choose to populate. No one other than the Account holder and an AuthGroup administrator can access this data directly. Organizations or other entities may request access to the data which an Account holder can agree to supply or deny. Secured Profiles exist either as an encrypted object in the UE Auth DB or on an external device.
* **Account Management** - The ability to define and administrate accounts (users) within the context of an AuthGroup, Organization, or Domain. This feature is what allows both self-managed B2C accounts and B2B enterprise account management to coexist.
* **Organization Management** - The ability to define collections of accounts within an AuthGroup that have common access to things like customers or departments. For example: If Sage Industries has an AuthGroup representing a pool of unique users, they may also have a b2b customer called Acme Rockets Inc. which some of their users would need to access. Acme Rockets Inc. is an Organization within the Sage Industries AuthGroup.
* **Organization User Profiles** - Even though the Account itself provides only a limited amount of personal information, an Organization may need to manage additional descriptive profile information for users they associate to that Org. Organizations may need to define information about their users such as first and last name, address, or other data over which they wish to have a measure of control. This data is limited in scope to the Organization itself and access is limited to Organization administrators or the Account holder. As such, Organization User Profiles are unique only to the Organization but reference a single unique Account in the AuthGroup. One Account could have as many Organization User Profiles as there are Organizations to which the Account has been given access. In contrast, Secured Profiles (functionality pending) are entirely controlled by the Account holder (user) and not accessible by anyone other than that user. Secured Profile data can be requested but must always be actively approved and provided or denied by the User. In future iterations, it will be possible to request an Organization User Profile be seeded from a Secured Profile.
* **Domain Management** - Domains further subsets of Organizations which create finer access control. For example: Lets say Sage Industries sells Enterprise Resource Management (ERM) software to Acme Rockets Inc. Sage Industries has a large global pool of users, this is their AuthGroup, and some of those users need access to Acme Rockets Inc. which is represented as an Organization within Sage Industries. Acme Rockets has multiple departments that use the new ERM software and each needs different access to that software. Each department could be represented as a Domain with in the Acme Rockets Organization.
* **Product Management** - Product Management allows you to define the products to which your users, organizations, or domains will need access and permissions. Products could be public with self-service access or private requiring admin provided access.
* **Role Management** - Roles are groupings of permissions which can be applied to Accounts (users) within the context of an Organization, Domain, and Product.
* **Permission Management** - Permissions are nothing more than a data record indicating a coupling of a TARGET and an allowed ACTION within the context of a Product. The UE Auth Permissions service does not enforce permissions, it defines them. Permissions will be present on tokens either directly or through a provided link on the token depending on their size. The permissions provided on the token can be scoped to a single organization/domain/product for that user or return all possible permissions.
* **Product Access** - Product Access is the notion that access to a specific Product can be defined for Accounts, Organizations and Domains so that when a user's access privileges are queried, it is clear if they should or should not be able to interact with a given Product. Product Access further provides context as to which Roles and Permissions that a user may have are applicable at any given time. In UE Auth, Product Access is a function of Product association to Organizations (associatedProducts) and Domains (associatedOrgProducts), where Domains can not be associated to a Product that was not first associated to the parent Organization. Users are provided access by being associated to a Domains and through this association, inherit access to any Products associated to that Domain.
* **Plugins and Notifications** - Plugins are external interface connections. Currently, the only plugin defined is the Notification Plugin. When enabled, the notification Plugin defines an oAuth Client for an external service that can process email or sms requests on behalf of the UE Auth service. All Notification authorizations and tokens are in the context of the Root AuthGroup, regardless of which AuthGroup is initiating a notification. When a notification is required for something such as a password reset or access to an organization, a Client_Credential token is generated and used to send a REST POST request to the external notification service, which the operator of UE Auth is free to define and build in whatever way is required. To be clear, neither this service, nor any provided by United Effects, provides the functionality of the external notification service at this time. UE Auth assumes that this service will validate the Client_Credential token and then proceed to process the request and using whatever communication system available to it, notify the intended recipient of the notification.
* **Operations** - Operations are basically commands using the REST interface to manage actions against system resources. Operations can for example initiate a password reset, rotate an oAuth client's secret, or even completely rotate the public and private OIDC configuration keys of your AuthGroup.

# API Documentation and Demo

* [Demo Service](https://qa.ueauth.io)
* The UE Auth API is well documented and available here: https://qa.ueauth.io/api
* You can create an AuthGroup and experiment with the API in the demo account using swagger: https://qa.ueauth.io/swagger
   * See Getting Started below for details
* Once you have an AuthGroup, you can actually utilize the AuthGroup to login directly from swagger by inserting the group into the swagger URL as follows: https://qa.ueauth.io/{yourgroup id or prettyName}/swagger
   * Click Authorize and scroll down to the Code Authorization flow. You'll need your AuthGroup associated client_id and client_secret, which would have been provided when you signed up
   * Please note, you will still need to enter a value into the required group fields throughout the API to make openapi requests; however, for your convenience, the ID of the authgroup you've selected is displayed and used rather than whatever you may enter in the field.

# Object Relationships

![Object Relationship Diagram](https://unitedeffects.com/docs/object-relationships.jpeg)

## Example

![Example of Object Relationships in Practice](https://unitedeffects.com/docs/access-relationships-example.jpeg)

From the example, we can see that User C is actually the Sage Industries AuthGroup Administrator. We can see that Sage Industries has a customer setup as an Organization and that User D is the Organization Administrator for that customer, allowing User D to manage their own users. User D will have created another Domain under their customer Organization called "North American Domain" and provided access to User B, effectively giving User B access to Products B and C (presumably licensed to the customer). Finally, we see User A as a member of the AuthGroup but not associated to any of the Organizations. As a member, User A can only access a Product designed for B2C style access, Product D. Any member of this AuthGroup can access Product D and it is up to Product D itself to distinguish any additional access patterns internally.

# Permissions Overview

A detailed overview of how permissions and roles manage access to the diagramed resources can be found here: https://github.com/UnitedEffects/ueauth/wiki/UE-Auth-Permissions

# Next Steps

* [Getting Started](https://github.com/UnitedEffects/ueauth/wiki/Getting-Started)
* [Local Setup](https://github.com/UnitedEffects/ueauth/wiki/Local-Setup)
* [Specifications](https://github.com/UnitedEffects/ueauth/wiki/Specifications)
* System Configuration - Coming Soon
* [AuthGroup Configuration](https://github.com/UnitedEffects/ueauth/wiki/AuthGroup-Configuration)
* [Notification Plugin](https://github.com/UnitedEffects/ueauth/wiki/Notification-Plugin)
* [FAQ & Tips](https://github.com/UnitedEffects/ueauth/wiki/FAQ-and-Tips)

Copyright (c) 2021 [United Effects LLC](https://unitedeffects.com), all rights reserved.