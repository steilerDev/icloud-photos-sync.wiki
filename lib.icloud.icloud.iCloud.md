# Class: iCloud

[lib/icloud/icloud](../wiki/lib.icloud.icloud).iCloud

This class holds the iCloud connection

## Hierarchy

- `EventEmitter`

  ↳ **`iCloud`**

## Table of contents

### Constructors

- [constructor](../wiki/lib.icloud.icloud.iCloud#constructor)

### Properties

- [auth](../wiki/lib.icloud.icloud.iCloud#auth)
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
- [mfaReceived](../wiki/lib.icloud.icloud.iCloud#mfareceived)

## Constructors

### constructor

• **new iCloud**(`cliOpts`)

Creates a new iCloud Object

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cliOpts` | `OptionValues` | The read CLI options containing username, password and MFA server port |

#### Overrides

EventEmitter.constructor

#### Defined in

[lib/icloud/icloud.ts:46](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.ts#L46)

## Properties

### auth

• **auth**: [`iCloudAuth`](../wiki/lib.icloud.auth.iCloudAuth)

Authentication object of the current iCloud session

#### Defined in

[lib/icloud/icloud.ts:25](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.ts#L25)

___

### logger

• `Private` **logger**: `Logger`

Default logger for the class

#### Defined in

[lib/icloud/icloud.ts:20](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.ts#L20)

___

### mfaServer

• **mfaServer**: [`MFAServer`](../wiki/lib.icloud.mfa-server.mfa-server.MFAServer)

Server object to input MFA code

#### Defined in

[lib/icloud/icloud.ts:30](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.ts#L30)

___

### photos

• **photos**: [`iCloudPhotos`](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos) = `null`

Access to the iCloud Photos service

#### Defined in

[lib/icloud/icloud.ts:35](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.ts#L35)

___

### ready

• **ready**: `Promise`<`void`\>

A promise that will resolve, once the object is ready or reject, in case there is an error

#### Defined in

[lib/icloud/icloud.ts:40](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.ts#L40)

## Methods

### authenticate

▸ **authenticate**(): `Promise`<`void`\>

Initiatiates authentication flow
Tries to directly login using trustToken, otherwise starts MFA flow

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/icloud/icloud.ts:93](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.ts#L93)

___

### getReady

▸ **getReady**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

- A promise, that will resolve once this objects emits 'READY' or reject if it emits 'ERROR'

#### Defined in

[lib/icloud/icloud.ts:82](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.ts#L82)

___

### getTokens

▸ **getTokens**(): `void`

Acquires sessionToken and two factor trust token after succesfull authentication

#### Returns

`void`

#### Defined in

[lib/icloud/icloud.ts:187](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.ts#L187)

___

### getiCloudCookies

▸ **getiCloudCookies**(): `void`

Acquiring necessary cookies from trust and auth token for further processing & gets the user specific domain to interact with the Photos backend

#### Returns

`void`

#### Defined in

[lib/icloud/icloud.ts:215](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.ts#L215)

___

### getiCloudPhotosReady

▸ **getiCloudPhotosReady**(): `void`

Creating iCloud Photos sub-class and linking it

#### Returns

`void`

#### Defined in

[lib/icloud/icloud.ts:249](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.ts#L249)

___

### mfaReceived

▸ **mfaReceived**(`mfa`): `void`

Enters and validates the MFA code in order to acquire necessary account tokens

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `mfa` | `string` | The MFA code |

#### Returns

`void`

#### Defined in

[lib/icloud/icloud.ts:151](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.ts#L151)
