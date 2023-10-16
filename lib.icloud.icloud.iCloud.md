# Class: iCloud

[lib/icloud/icloud](../wiki/lib.icloud.icloud).iCloud

This class holds the iCloud connection

## Table of contents

### Constructors

- [constructor](../wiki/lib.icloud.icloud.iCloud#constructor)

### Properties

- [mfaServer](../wiki/lib.icloud.icloud.iCloud#mfaserver)
- [photos](../wiki/lib.icloud.icloud.iCloud#photos)

### Methods

- [acquirePCSCookies](../wiki/lib.icloud.icloud.iCloud#acquirepcscookies)
- [authenticate](../wiki/lib.icloud.icloud.iCloud#authenticate)
- [getLegacyLogin](../wiki/lib.icloud.icloud.iCloud#getlegacylogin)
- [getPhotosReady](../wiki/lib.icloud.icloud.iCloud#getphotosready)
- [getReady](../wiki/lib.icloud.icloud.iCloud#getready)
- [getSRPLogin](../wiki/lib.icloud.icloud.iCloud#getsrplogin)
- [getTokens](../wiki/lib.icloud.icloud.iCloud#gettokens)
- [resendMFA](../wiki/lib.icloud.icloud.iCloud#resendmfa)
- [setupAccount](../wiki/lib.icloud.icloud.iCloud#setupaccount)
- [submitMFA](../wiki/lib.icloud.icloud.iCloud#submitmfa)

## Constructors

### constructor

• **new iCloud**()

Creates a new iCloud Object
 iCPSEventCloud.ERROR - If the MFA code is required and the failOnMfa flag is set - the iCPSError is provided as argument

#### Defined in

[lib/icloud/icloud.ts:32](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/icloud.ts#L32)

## Properties

### mfaServer

• **mfaServer**: [`MFAServer`](../wiki/lib.icloud.mfa.mfa-server.MFAServer)

Server object to input MFA code

#### Defined in

[lib/icloud/icloud.ts:21](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/icloud.ts#L21)

___

### photos

• **photos**: [`iCloudPhotos`](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos)

Access to the iCloud Photos service

#### Defined in

[lib/icloud/icloud.ts:26](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/icloud.ts#L26)

## Methods

### acquirePCSCookies

▸ **acquirePCSCookies**(): `Promise`<`void`\>

Acquires PCS cookies for ADP accounts
 iCPSEventCloud.ACCOUNT_READY - When account is ready to be used
 iCPSEventCloud.ERROR - When an error occurs - provides iCPSError as argument

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/icloud/icloud.ts:360](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/icloud.ts#L360)

___

### authenticate

▸ **authenticate**(): `Promise`<`boolean`\>

Initiates authentication flow. Tries to directly login using trustToken, otherwise starts MFA flow
 iCPSEventCloud.AUTHENTICATION_STARTED - When authentication is started
 iCPSEventCloud.MFA_REQUIRED - When MFA is required
 iCPSEventCloud.TRUSTED - When device is trusted - provides trust token as argument
 iCPSEventCloud.ERROR - When an error occurs - provides iCPSError as argument

#### Returns

`Promise`<`boolean`\>

#### Defined in

[lib/icloud/icloud.ts:94](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/icloud.ts#L94)

___

### getLegacyLogin

▸ **getLegacyLogin**(): [url: string, payload: any]

Generates the legacy plain-text login payload and url

#### Returns

[url: string, payload: any]

A tuple containing the url and payload required for the legacy login method

#### Defined in

[lib/icloud/icloud.ts:169](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/icloud.ts#L169)

___

### getPhotosReady

▸ **getPhotosReady**(): `Promise`<`void`\>

Creating iCloud Photos sub-class and linking it
 iCPSEventCloud.ERROR - When an error occurs - provides iCPSError as argument

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/icloud/icloud.ts:385](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/icloud.ts#L385)

___

### getReady

▸ **getReady**(): `Promise`<`boolean`\>

#### Returns

`Promise`<`boolean`\>

A promise that will resolve to true, if the connection was established successfully, false in case the MFA code was not provided in time or reject, in case there is an error

#### Defined in

[lib/icloud/icloud.ts:72](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/icloud.ts#L72)

___

### getSRPLogin

▸ **getSRPLogin**(`authenticator?`): `Promise`<[url: string, payload: any]\>

Generates the SRP login payload and url from the iCloud server challenge

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `authenticator` | [`iCloudCrypto`](../wiki/lib.icloud.icloud.crypto.iCloudCrypto) | The authenticator crypto instance for generating the SRP proof - parameterized for testing purposes, will be initiated by default |

#### Returns

`Promise`<[url: string, payload: any]\>

A tuple containing the url and payload required for the SRP login method

#### Defined in

[lib/icloud/icloud.ts:188](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/icloud.ts#L188)

___

### getTokens

▸ **getTokens**(): `Promise`<`void`\>

Acquires sessionToken and two factor trust token after successful authentication
 iCPSEventCloud.TRUSTED - When trust token has been acquired - provides trust token as argument
 iCPSEventCloud.ERROR - When an error occurs - provides iCPSError as argument

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/icloud/icloud.ts:299](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/icloud.ts#L299)

___

### resendMFA

▸ **resendMFA**(`method`): `Promise`<`void`\>

This function will ask the iCloud backend, to re-send the MFA token, using the provided method and number

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `method` | [`MFAMethod`](../wiki/lib.icloud.mfa.mfa-method.MFAMethod) | The method to be used |

#### Returns

`Promise`<`void`\>

A promise that resolves once all activity has been completed
 iCPSEventRuntimeWarning.MFA_ERROR - When the resend failed - provides iCPSError as argument

#### Defined in

[lib/icloud/icloud.ts:228](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/icloud.ts#L228)

___

### setupAccount

▸ **setupAccount**(): `Promise`<`void`\>

Acquiring necessary cookies from trust and auth token for further processing. Also gets the user specific domain to interact with the Photos backend
 iCPSEventCloud.ACCOUNT_READY - When account is ready to be used
 iCPSEventCloud.SESSION_EXPIRED - When the session token has expired
 iCPSEventCloud.PCS_REQUIRED - When the account is setup using ADP and PCS cookies are required
 iCPSEventCloud.ERROR - When an error occurs - provides iCPSError as argument

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/icloud/icloud.ts:326](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/icloud.ts#L326)

___

### submitMFA

▸ **submitMFA**(`method`, `mfa`): `Promise`<`void`\>

Enters and validates the MFA code in order to acquire necessary account tokens

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `method` | [`MFAMethod`](../wiki/lib.icloud.mfa.mfa-method.MFAMethod) | - |
| `mfa` | `string` | The MFA code iCPSEventCloud.AUTHENTICATED - When authentication is successful iCPSEventCloud.ERROR - When an error occurs - provides iCPSError as argument |

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/icloud/icloud.ts:263](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/icloud.ts#L263)
