# Class: iCloud

[lib/icloud/icloud](../wiki/lib.icloud.icloud).iCloud

This class holds the iCloud connection

Emits:
  * 'ready' when the instance is authenticated and ready to process requests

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
- [\_instance](../wiki/lib.icloud.icloud.iCloud#_instance)

### Methods

- [authenticate](../wiki/lib.icloud.icloud.iCloud#authenticate)
- [getTokens](../wiki/lib.icloud.icloud.iCloud#gettokens)
- [getiCloudCookies](../wiki/lib.icloud.icloud.iCloud#geticloudcookies)
- [getiCloudPhotosReady](../wiki/lib.icloud.icloud.iCloud#geticloudphotosready)
- [mfaReceived](../wiki/lib.icloud.icloud.iCloud#mfareceived)
- [getInstance](../wiki/lib.icloud.icloud.iCloud#getinstance)

## Constructors

### constructor

• `Private` **new iCloud**(`username`, `password`, `mfaPort`)

Creates a new iCloud Object - Can only be acquired as singleton

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `username` | `string` | The iCloud username |
| `password` | `string` | The iCloud password |
| `mfaPort` | `number` | The port to start the MFA server on |

#### Overrides

EventEmitter.constructor

#### Defined in

[icloud/icloud.ts:51](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.ts#L51)

## Properties

### auth

• **auth**: [`iCloudAuth`](../wiki/lib.icloud.icloud.auth.iCloudAuth)

Authentication object of the current iCloud session

#### Defined in

[icloud/icloud.ts:28](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.ts#L28)

___

### logger

• **logger**: `Logger`

Default logger for the class

#### Defined in

[icloud/icloud.ts:43](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.ts#L43)

___

### mfaServer

• **mfaServer**: [`MFAServer`](../wiki/lib.mfa-server.MFAServer)

Server object to input MFA code

#### Defined in

[icloud/icloud.ts:33](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.ts#L33)

___

### photos

• **photos**: [`iCloudPhotos`](../wiki/lib.icloud.photos.icloud.photos.iCloudPhotos) = `null`

Access to the iCloud Photos service

#### Defined in

[icloud/icloud.ts:38](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.ts#L38)

___

### \_instance

▪ `Static` `Private` **\_instance**: [`iCloud`](../wiki/lib.icloud.icloud.iCloud)

Singleton

#### Defined in

[icloud/icloud.ts:23](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.ts#L23)

## Methods

### authenticate

▸ **authenticate**(): `void`

Initiatiates authentication flow
Tries to directly login using trustToken, otherwise starts MFA flow

#### Returns

`void`

#### Defined in

[icloud/icloud.ts:94](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.ts#L94)

___

### getTokens

▸ **getTokens**(): `void`

Acquires sessionToken and two factor trust token after succesfull authentication

#### Returns

`void`

#### Defined in

[icloud/icloud.ts:182](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.ts#L182)

___

### getiCloudCookies

▸ **getiCloudCookies**(): `void`

Acquiring necessary cookies from trust and auth token for further processing

#### Returns

`void`

#### Defined in

[icloud/icloud.ts:210](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.ts#L210)

___

### getiCloudPhotosReady

▸ **getiCloudPhotosReady**(): `void`

Creating iCloud Photos sub-class and linking it

#### Returns

`void`

#### Defined in

[icloud/icloud.ts:244](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.ts#L244)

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

[icloud/icloud.ts:146](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.ts#L146)

___

### getInstance

▸ `Static` **getInstance**(`username`, `password`, `mfaPort`): [`iCloud`](../wiki/lib.icloud.icloud.iCloud)

Facilitator function for iCloud

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `username` | `string` | The iCloud username |
| `password` | `string` | The iCloud password |
| `mfaPort` | `number` | The port for the MFA receiving server |

#### Returns

[`iCloud`](../wiki/lib.icloud.icloud.iCloud)

#### Defined in

[icloud/icloud.ts:82](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.ts#L82)
