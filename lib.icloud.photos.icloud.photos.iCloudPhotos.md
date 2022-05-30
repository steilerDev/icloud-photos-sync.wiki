# Class: iCloudPhotos

[lib/icloud/photos/icloud.photos](../wiki/lib.icloud.photos.icloud.photos).iCloudPhotos

This class holds connection and state with the iCloud Photos Backend and provides functions to access the data stored there

## Hierarchy

- `EventEmitter`

  ↳ **`iCloudPhotos`**

## Table of contents

### Constructors

- [constructor](../wiki/lib.icloud.photos.icloud.photos.iCloudPhotos#constructor)

### Properties

- [auth](../wiki/lib.icloud.photos.icloud.photos.iCloudPhotos#auth)
- [logger](../wiki/lib.icloud.photos.icloud.photos.iCloudPhotos#logger)

### Methods

- [checkingIndexingStatus](../wiki/lib.icloud.photos.icloud.photos.iCloudPhotos#checkingindexingstatus)
- [getServiceEndpoint](../wiki/lib.icloud.photos.icloud.photos.iCloudPhotos#getserviceendpoint)
- [performQuery](../wiki/lib.icloud.photos.icloud.photos.iCloudPhotos#performquery)
- [setup](../wiki/lib.icloud.photos.icloud.photos.iCloudPhotos#setup)

## Constructors

### constructor

• **new iCloudPhotos**(`auth`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `auth` | [`iCloudAuth`](../wiki/lib.icloud.icloud.auth.iCloudAuth) |

#### Overrides

EventEmitter.constructor

#### Defined in

[icloud/photos/icloud.photos.ts:19](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/photos/icloud.photos.ts#L19)

## Properties

### auth

• **auth**: [`iCloudAuth`](../wiki/lib.icloud.icloud.auth.iCloudAuth)

Cookie required to authenticate against the iCloud Services

#### Defined in

[icloud/photos/icloud.photos.ts:15](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/photos/icloud.photos.ts#L15)

___

### logger

• **logger**: `Logger`

#### Defined in

[icloud/photos/icloud.photos.ts:17](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/photos/icloud.photos.ts#L17)

## Methods

### checkingIndexingStatus

▸ **checkingIndexingStatus**(): `void`

Checking indexing state of photos service (sync should only safely be performed, after indexing is completed)

#### Returns

`void`

#### Defined in

[icloud/photos/icloud.photos.ts:77](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/photos/icloud.photos.ts#L77)

___

### getServiceEndpoint

▸ **getServiceEndpoint**(`ext`): `string`

Builds the full service endpoint URL based on currently assigned iCP domain

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ext` | `string` | The service endpoint extension applied to the base domain |

#### Returns

`string`

#### Defined in

[icloud/photos/icloud.photos.ts:42](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/photos/icloud.photos.ts#L42)

___

### performQuery

▸ **performQuery**(`recordType`, `callback`): `void`

Performs an arbitrary iCloud Photos Query

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `recordType` | `string` | The recordType requested in the query |
| `callback` | (`res`: `AxiosResponse`<`any`, `any`\>) => `void` | A callback, executed upon sucessfull execution of the query |

#### Returns

`void`

#### Defined in

[icloud/photos/icloud.photos.ts:101](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/photos/icloud.photos.ts#L101)

___

### setup

▸ **setup**(): `void`

Starting iCloud Photos service, acquiring all necessary account information stored in iCloudAuth.iCloudPhotosAccount

#### Returns

`void`

#### Defined in

[icloud/photos/icloud.photos.ts:49](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/photos/icloud.photos.ts#L49)
