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
- [axios](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#axios)
- [logger](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#logger)
- [ready](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#ready)

### Methods

- [checkingIndexingStatus](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#checkingindexingstatus)
- [deleteAssets](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#deleteassets)
- [downloadAsset](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#downloadasset)
- [fetchAlbumRecords](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#fetchalbumrecords)
- [fetchAllAlbumRecords](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#fetchallalbumrecords)
- [fetchAllPictureRecords](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#fetchallpicturerecords)
- [getReady](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#getready)
- [getServiceEndpoint](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#getserviceendpoint)
- [performOperation](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#performoperation)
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

[src/lib/icloud/icloud-photos/icloud-photos.ts:42](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L42)

## Properties

### auth

• `Private` **auth**: [`iCloudAuth`](../wiki/lib.icloud.auth.iCloudAuth)

Cookie required to authenticate against the iCloud Services

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:26](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L26)

___

### axios

• **axios**: `AxiosInstance`

Local axios instance to handle network requests

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:31](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L31)

___

### logger

• `Private` **logger**: `Logger`

Default logger for this class

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:21](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L21)

___

### ready

• **ready**: `Promise`<`void`\>

A promise that will resolve, once the object is ready or reject, in case there is an error

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:36](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L36)

## Methods

### checkingIndexingStatus

▸ **checkingIndexingStatus**(): `Promise`<`void`\>

Checking indexing state of photos service (sync should only safely be performed, after indexing is completed)
Will emit READY, INDEX_IN_PROGRESS or ERROR

#### Returns

`Promise`<`void`\>

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:111](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L111)

___

### deleteAssets

▸ **deleteAssets**(`recordNames`): `Promise`<`void`\>

Deletes the records in the remote library

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `recordNames` | `string`[] | A list of record names that need to be deleted |

#### Returns

`Promise`<`void`\>

A Promise, that fulfils once the operation has been performed

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:467](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L467)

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

[src/lib/icloud/icloud-photos/icloud-photos.ts:448](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L448)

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

[src/lib/icloud/icloud-photos/icloud-photos.ts:271](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L271)

___

### fetchAllAlbumRecords

▸ **fetchAllAlbumRecords**(): `Promise`<[`CPLAlbum`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum)[]\>

Fetches all album records, traversing the directory tree

#### Returns

`Promise`<[`CPLAlbum`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum)[]\>

An array of all album records in the account
Since we are requesting them based on parent folder and are starting from the root folder the results array should yield: If folder A is closer to the root than folder B, the index of A is smaller than the index of B

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:240](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L240)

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

[src/lib/icloud/icloud-photos/icloud-photos.ts:329](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L329)

___

### getReady

▸ **getReady**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

- A promise, that will resolve once this objects emits 'READY' or reject if it emits 'ERROR'

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:57](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L57)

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

The full URL to the current active service endpoint

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:69](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L69)

___

### performOperation

▸ **performOperation**(`operationType`, `fields`, `recordNames`): `Promise`<`any`[]\>

Performs a single operation with the iCloud Backend

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `operationType` | `string` | The type of operation, that should be performed |
| `fields` | `any` | The fields to be altered |
| `recordNames` | `string`[] | The list of recordNames of the asset the operation should be performed on |

#### Returns

`Promise`<`any`[]\>

An array of records that have been altered

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:196](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L196)

___

### performQuery

▸ **performQuery**(`recordType`, `filterBy?`, `resultsLimit?`, `desiredKeys?`): `Promise`<`any`[]\>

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

[src/lib/icloud/icloud-photos/icloud-photos.ts:147](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L147)

___

### setup

▸ **setup**(): `Promise`<`void`\>

Starting iCloud Photos service, acquiring all necessary account information stored in iCloudAuth.iCloudPhotosAccount
Will emit SETUP_COMPLETE or ERROR

#### Returns

`Promise`<`void`\>

A promise, that will resolve once the service is available or reject in case of an error

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:82](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L82)
