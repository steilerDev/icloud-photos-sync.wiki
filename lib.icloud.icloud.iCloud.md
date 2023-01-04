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
- [getReady](../wiki/lib.icloud.icloud.iCloud#getready)
- [getTokens](../wiki/lib.icloud.icloud.iCloud#gettokens)
- [getiCloudCookies](../wiki/lib.icloud.icloud.iCloud#geticloudcookies)
- [getiCloudPhotosReady](../wiki/lib.icloud.icloud.iCloud#geticloudphotosready)
- [resendMFA](../wiki/lib.icloud.icloud.iCloud#resendmfa)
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

[src/lib/icloud/icloud.ts:53](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/icloud.ts#L53)

## Properties

### auth

• **auth**: [`iCloudAuth`](../wiki/lib.icloud.auth.iCloudAuth)

Authentication object of the current iCloud session

#### Defined in

[src/lib/icloud/icloud.ts:27](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/icloud.ts#L27)

___

### axios

• **axios**: `AxiosInstance`

Local axios instance to handle network requests

#### Defined in

[src/lib/icloud/icloud.ts:47](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/icloud.ts#L47)

___

### logger

• **logger**: `Logger`

Default logger for the class

#### Defined in

[src/lib/icloud/icloud.ts:22](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/icloud.ts#L22)

___

### mfaServer

• **mfaServer**: [`MFAServer`](../wiki/lib.icloud.mfa.mfa-server.MFAServer)

Server object to input MFA code

#### Defined in

[src/lib/icloud/icloud.ts:32](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/icloud.ts#L32)

___

### photos

• **photos**: [`iCloudPhotos`](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos) = `null`

Access to the iCloud Photos service

#### Defined in

[src/lib/icloud/icloud.ts:37](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/icloud.ts#L37)

___

### ready

• **ready**: `Promise`<`void`\>

A promise that will resolve, once the object is ready or reject, in case there is an error

#### Defined in

[src/lib/icloud/icloud.ts:42](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/icloud.ts#L42)

## Methods

### authenticate

▸ **authenticate**(): `Promise`<`void`\>

Initiates authentication flow
Tries to directly login using trustToken, otherwise starts MFA flow

#### Returns

`Promise`<`void`\>

#### Defined in

[src/lib/icloud/icloud.ts:116](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/icloud.ts#L116)

___

### getReady

▸ **getReady**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

- A promise, that will resolve once this objects emits 'READY' or reject if it emits 'ERROR'

#### Defined in

[src/lib/icloud/icloud.ts:105](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/icloud.ts#L105)

___

### getTokens

▸ **getTokens**(): `Promise`<`void`\>

Acquires sessionToken and two factor trust token after successful authentication

#### Returns

`Promise`<`void`\>

#### Defined in

[src/lib/icloud/icloud.ts:257](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/icloud.ts#L257)

___

### getiCloudCookies

▸ **getiCloudCookies**(): `Promise`<`void`\>

Acquiring necessary cookies from trust and auth token for further processing & gets the user specific domain to interact with the Photos backend
If trustToken has recently been acquired, this function can be used to reset the iCloud Connection

#### Returns

`Promise`<`void`\>

#### Defined in

[src/lib/icloud/icloud.ts:282](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/icloud.ts#L282)

___

### getiCloudPhotosReady

▸ **getiCloudPhotosReady**(): `Promise`<`void`\>

Creating iCloud Photos sub-class and linking it

#### Returns

`Promise`<`void`\>

#### Defined in

[src/lib/icloud/icloud.ts:308](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/icloud.ts#L308)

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

[src/lib/icloud/icloud.ts:193](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/icloud.ts#L193)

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

[src/lib/icloud/icloud.ts:230](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/icloud.ts#L230)
