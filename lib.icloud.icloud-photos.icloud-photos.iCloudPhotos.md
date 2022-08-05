# Class: iCloudPhotos

[lib/icloud/icloud-photos/icloud-photos](../wiki/lib.icloud.icloud-photos.icloud-photos).iCloudPhotos

This class holds connection and state with the iCloud Photos Backend and provides functions to access the data stored there

## Hierarchy

- `EventEmitter`

  ↳ **`iCloudPhotos`**

## Table of contents

### Constructors

- [constructor](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#constructor)

### Properties

- [auth](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#auth)
- [logger](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#logger)

### Methods

- [checkingIndexingStatus](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#checkingindexingstatus)
- [downloadAsset](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#downloadasset)
- [fetchAlbumRecords](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#fetchalbumrecords)
- [fetchAllAlbumRecords](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#fetchallalbumrecords)
- [fetchAllPictureRecords](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#fetchallpicturerecords)
- [getServiceEndpoint](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#getserviceendpoint)
- [performPromiseQuery](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#performpromisequery)
- [performQuery](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#performquery)
- [setup](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#setup)

## Constructors

### constructor

• **new iCloudPhotos**(`auth`)

Creates a new iCloud Photos Class

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `auth` | [`iCloudAuth`](../wiki/lib.icloud.auth.iCloudAuth) | The populated authentication object |

#### Overrides

EventEmitter.constructor

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:30](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/icloud-photos.ts#L30)

## Properties

### auth

• `Private` **auth**: [`iCloudAuth`](../wiki/lib.icloud.auth.iCloudAuth)

Cookie required to authenticate against the iCloud Services

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:24](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/icloud-photos.ts#L24)

___

### logger

• `Private` **logger**: `Logger`

Default logger for this class

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:19](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/icloud-photos.ts#L19)

## Methods

### checkingIndexingStatus

▸ **checkingIndexingStatus**(): `void`

Checking indexing state of photos service (sync should only safely be performed, after indexing is completed)
Will emit READY, INDEX_IN_PROGRESS or ERROR

#### Returns

`void`

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:77](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/icloud-photos.ts#L77)

___

### downloadAsset

▸ **downloadAsset**(`asset`): `Promise`<`AxiosResponse`<`any`, `any`\>\>

Downloads an asset using the 'stream' method

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `asset` | [`Asset`](../wiki/lib.photos-library.model.asset.Asset) | The asset to be downloaded |

#### Returns

`Promise`<`AxiosResponse`<`any`, `any`\>\>

A promise, that -once resolved-, contains the Axios response

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:404](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/icloud-photos.ts#L404)

___

### fetchAlbumRecords

▸ **fetchAlbumRecords**(`parentId?`): `Promise`<[`CPLAlbum`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum)[]\>

Fetching a list of albums identified by their parent. If parent is undefined, all albums without parent will be returned

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `parentId?` | `string` | The record name of the parent folder, or empty |

#### Returns

`Promise`<[`CPLAlbum`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum)[]\>

An array of folder and album records. Unwanted folders and folder types are filtered out. Albums have their items included (as a promise)

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:216](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/icloud-photos.ts#L216)

___

### fetchAllAlbumRecords

▸ **fetchAllAlbumRecords**(): `Promise`<[`CPLAlbum`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum)[]\>

Fetches all album records, traversing the directory tree

#### Returns

`Promise`<[`CPLAlbum`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum)[]\>

An array of all album records in the account
Since we are requesting them based on parent folder and are starting from the root folder the results array should yield: If folder A is closer to the root than folder B, the index of A is smaller than the index of B

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:185](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/icloud-photos.ts#L185)

___

### fetchAllPictureRecords

▸ **fetchAllPictureRecords**(`parentId?`): `Promise`<[[`CPLAsset`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAsset)[], [`CPLMaster`](../wiki/lib.icloud.icloud-photos.query-parser.CPLMaster)[]]\>

Fetching all pictures associated to an album, identified by parentId

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `parentId?` | `string` | The record name of the album, if undefined all pictures will be returned |

#### Returns

`Promise`<[[`CPLAsset`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAsset)[], [`CPLMaster`](../wiki/lib.icloud.icloud-photos.query-parser.CPLMaster)[]]\>

An array of CPLMaster and CPLAsset records

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:274](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/icloud-photos.ts#L274)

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

[lib/icloud/icloud-photos/icloud-photos.ts:40](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/icloud-photos.ts#L40)

___

### performPromiseQuery

▸ **performPromiseQuery**(`recordType`, `filterBy?`, `resultsLimit?`, `desiredKeys?`): `Promise`<`any`[]\>

Performs a query against the iCloud Photos Service

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `recordType` | `string` | The requested record type |
| `filterBy?` | `any`[] | An array of filter instructions |
| `resultsLimit?` | `number` | Results limit is maxed at 66 * 3 records (because every picture is returned three times) |
| `desiredKeys?` | `string`[] | The fields requested from the backend |

#### Returns

`Promise`<`any`[]\>

An array of records as returned by the backend

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:137](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/icloud-photos.ts#L137)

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

[lib/icloud/icloud-photos/icloud-photos.ts:102](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/icloud-photos.ts#L102)

___

### setup

▸ **setup**(): `void`

Starting iCloud Photos service, acquiring all necessary account information stored in iCloudAuth.iCloudPhotosAccount
Will emit SETUP_COMPLETE or ERROR

#### Returns

`void`

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:48](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/icloud-photos.ts#L48)
