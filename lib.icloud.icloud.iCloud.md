# Class: iCloud

[lib/icloud/icloud](../wiki/lib.icloud.icloud).iCloud

This class holds the iCloud connection
The authentication flow -followed by this class- is documented in a [Miro Board](https://miro.com/app/board/uXjVOxcisIM=/?share_link_id=646572552229).

## Hierarchy

- `EventEmitter`

  ↳ **`iCloud`**

## Table of contents

### Constructors

- [constructor](../wiki/lib.icloud.icloud.iCloud#constructor)

### Properties

- [auth](../wiki/lib.icloud.icloud.iCloud#auth)
- [axios](../wiki/lib.icloud.icloud.iCloud#axios)
- [logger](../wiki/lib.icloud.icloud.iCloud#logger)
- [mfaServer](../wiki/lib.icloud.icloud.iCloud#mfaserver)
- [photos](../wiki/lib.icloud.icloud.iCloud#photos)
- [ready](../wiki/lib.icloud.icloud.iCloud#ready)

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

• **new iCloud**(`app`)

Creates a new iCloud Object

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `app` | [`iCloudApp`](../wiki/app.icloud-app.iCloudApp) | The app object holding CLI options containing username, password and MFA server port |

#### Overrides

EventEmitter.constructor

#### Defined in

[src/lib/icloud/icloud.ts:54](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud.ts#L54)

## Properties

### auth

• **auth**: [`iCloudAuth`](../wiki/lib.icloud.auth.iCloudAuth)

Authentication object of the current iCloud session

#### Defined in

[src/lib/icloud/icloud.ts:28](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud.ts#L28)

___

### axios

• **axios**: `AxiosInstance`

Local axios instance to handle network requests

#### Defined in

[src/lib/icloud/icloud.ts:48](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud.ts#L48)

___

### logger

• **logger**: `Logger`

Default logger for the class

#### Defined in

[src/lib/icloud/icloud.ts:23](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud.ts#L23)

___

### mfaServer

• **mfaServer**: [`MFAServer`](../wiki/lib.icloud.mfa.mfa-server.MFAServer)

Server object to input MFA code

#### Defined in

[src/lib/icloud/icloud.ts:33](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud.ts#L33)

___

### photos

• **photos**: [`iCloudPhotos`](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos) = `null`

Access to the iCloud Photos service

#### Defined in

[src/lib/icloud/icloud.ts:38](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud.ts#L38)

___

### ready

• **ready**: `Promise`<`void`\>

A promise that will resolve, once the object is ready or reject, in case there is an error

#### Defined in

[src/lib/icloud/icloud.ts:43](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud.ts#L43)

## Methods

### authenticate

▸ **authenticate**(): `Promise`<`void`\>

Initiates authentication flow
Tries to directly login using trustToken, otherwise starts MFA flow

#### Returns

`Promise`<`void`\>

#### Defined in

[src/lib/icloud/icloud.ts:119](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud.ts#L119)

___

### getPhotosReady

▸ **getPhotosReady**(): `Promise`<`void`\>

Creating iCloud Photos sub-class and linking it

#### Returns

`Promise`<`void`\>

#### Defined in

[src/lib/icloud/icloud.ts:320](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud.ts#L320)

___

### getReady

▸ **getReady**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

- A promise, that will resolve once this objects emits 'READY' or reject if it emits 'ERROR'

#### Defined in

[src/lib/icloud/icloud.ts:108](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud.ts#L108)

___

### getTokens

▸ **getTokens**(): `Promise`<`void`\>

Acquires sessionToken and two factor trust token after successful authentication

#### Returns

`Promise`<`void`\>

#### Defined in

[src/lib/icloud/icloud.ts:271](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud.ts#L271)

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

#### Defined in

[src/lib/icloud/icloud.ts:208](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud.ts#L208)

___

### setupAccount

▸ **setupAccount**(): `Promise`<`void`\>

Acquiring necessary cookies from trust and auth token for further processing & gets the user specific domain to interact with the Photos backend
If trustToken has recently been acquired, this function can be used to reset the iCloud Connection

#### Returns

`Promise`<`void`\>

#### Defined in

[src/lib/icloud/icloud.ts:296](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud.ts#L296)

___

### submitMFA

▸ **submitMFA**(`method`, `mfa`): `Promise`<`void`\>

Enters and validates the MFA code in order to acquire necessary account tokens

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `method` | [`MFAMethod`](../wiki/lib.icloud.mfa.mfa-method.MFAMethod) | - |
| `mfa` | `string` | The MFA code |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/lib/icloud/icloud.ts:244](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud.ts#L244)
