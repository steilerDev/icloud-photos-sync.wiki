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

- [authenticate](../wiki/lib.icloud.icloud.iCloud#authenticate)
- [getPhotosReady](../wiki/lib.icloud.icloud.iCloud#getphotosready)
- [getReady](../wiki/lib.icloud.icloud.iCloud#getready)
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

[lib/icloud/icloud.ts:31](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud.ts#L31)

## Properties

### mfaServer

• **mfaServer**: [`MFAServer`](../wiki/lib.icloud.mfa.mfa-server.MFAServer)

Server object to input MFA code

#### Defined in

[lib/icloud/icloud.ts:20](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud.ts#L20)

___

### photos

• **photos**: [`iCloudPhotos`](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos)

Access to the iCloud Photos service

#### Defined in

[lib/icloud/icloud.ts:25](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud.ts#L25)

## Methods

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

[lib/icloud/icloud.ts:90](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud.ts#L90)

___

### getPhotosReady

▸ **getPhotosReady**(): `Promise`<`void`\>

Creating iCloud Photos sub-class and linking it
 iCPSEventCloud.ERROR - When an error occurs - provides iCPSError as argument

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/icloud/icloud.ts:291](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud.ts#L291)

___

### getReady

▸ **getReady**(): `Promise`<`boolean`\>

#### Returns

`Promise`<`boolean`\>

A promise that will resolve to true, if the connection was established successfully, false in case the MFA code was not provided in time or reject, in case there is an error

#### Defined in

[lib/icloud/icloud.ts:68](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud.ts#L68)

___

### getTokens

▸ **getTokens**(): `Promise`<`void`\>

Acquires sessionToken and two factor trust token after successful authentication
 iCPSEventCloud.TRUSTED - When trust token has been acquired - provides trust token as argument
 iCPSEventCloud.ERROR - When an error occurs - provides iCPSError as argument

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/icloud/icloud.ts:234](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud.ts#L234)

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

[lib/icloud/icloud.ts:173](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud.ts#L173)

___

### setupAccount

▸ **setupAccount**(): `Promise`<`void`\>

Acquiring necessary cookies from trust and auth token for further processing. Also gets the user specific domain to interact with the Photos backend
 iCPSEventCloud.ACCOUNT_READY - When account is ready to be used
 iCPSEventCloud.SESSION_EXPIRED - When the session token has expired
 iCPSEventCloud.ERROR - When an error occurs - provides iCPSError as argument

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/icloud/icloud.ts:260](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud.ts#L260)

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

[lib/icloud/icloud.ts:208](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud.ts#L208)
