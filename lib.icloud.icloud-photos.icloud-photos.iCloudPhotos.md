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
- [queryQueue](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#queryqueue)
- [ready](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#ready)

### Methods

- [buildAlbumRecordsRequest](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#buildalbumrecordsrequest)
- [buildPictureRecordsRequestsForZone](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#buildpicturerecordsrequestsforzone)
- [checkIndexingStatusForZone](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#checkindexingstatusforzone)
- [checkingIndexingStatus](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#checkingindexingstatus)
- [deleteAssets](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#deleteassets)
- [downloadAsset](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#downloadasset)
- [fetchAllCPLAlbums](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#fetchallcplalbums)
- [fetchAllCPLAssetsMasters](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#fetchallcplassetsmasters)
- [fetchAllPictureRecordsForZone](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#fetchallpicturerecordsforzone)
- [fetchCPLAlbums](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#fetchcplalbums)
- [filterAlbumRecord](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#filteralbumrecord)
- [filterPictureRecord](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#filterpicturerecord)
- [getPictureRecordsCountForZone](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#getpicturerecordscountforzone)
- [getReady](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#getready)
- [getServiceEndpoint](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#getserviceendpoint)
- [performOperation](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#performoperation)
- [performQuery](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#performquery)
- [setup](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#setup)

## Constructors

### constructor

• **new iCloudPhotos**(`app`, `auth`)

Creates a new iCloud Photos Class

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `app` | [`iCloudApp`](../wiki/app.icloud-app.iCloudApp) | - |
| `auth` | [`iCloudAuth`](../wiki/lib.icloud.auth.iCloudAuth) | The populated authentication object |

#### Overrides

EventEmitter.constructor

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:50](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L50)

## Properties

### auth

• **auth**: [`iCloudAuth`](../wiki/lib.icloud.auth.iCloudAuth)

Cookie required to authenticate against the iCloud Services

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:29](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L29)

___

### axios

• **axios**: `AxiosInstance`

Local axios instance to handle network requests

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:34](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L34)

___

### logger

• `Private` **logger**: `Logger`

Default logger for this class

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:24](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L24)

___

### queryQueue

• **queryQueue**: `default`<`default`, `QueueAddOptions`\>

The queue holding all query operations. Used to rate limit metadata fetching

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:44](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L44)

___

### ready

• **ready**: `Promise`<`void`\>

A promise that will resolve, once the object is ready or reject, in case there is an error

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:39](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L39)

## Methods

### buildAlbumRecordsRequest

▸ **buildAlbumRecordsRequest**(`folderId?`): `Promise`<`any`[]\>

Builds the request to receive all albums and folders for the given folder from the iCloud backend

**`Remarks`**

Since the shared library currently does not support it's own directory tree / WebUI does not show pictures in folders we only do this for the primary zone

#### Parameters

| Name | Type |
| :------ | :------ |
| `folderId?` | `string` |

#### Returns

`Promise`<`any`[]\>

A promise, that once resolved, contains all subfolders for the provided folder

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:313](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L313)

___

### buildPictureRecordsRequestsForZone

▸ **buildPictureRecordsRequestsForZone**(`zone`, `expectedNumberOfRecords`, `albumId?`): `Promise`<`any`[]\>[]

The iCloud API is limiting the amount of records that can be obtained with a single request.
This function will build separate requests, based on the expected size of the album.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `zone` | [`Zones`](../wiki/lib.icloud.icloud-photos.query-builder.Zones) | Defines the zone to be used |
| `expectedNumberOfRecords` | `number` | The amount of records expected within the given album |
| `albumId?` | `string` | The record name of the album, if undefined all pictures will be returned |

#### Returns

`Promise`<`any`[]\>[]

An array of Promises, that will resolve to arrays of picture records and the amount of pictures expected from the requests.

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:420](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L420)

___

### checkIndexingStatusForZone

▸ **checkIndexingStatusForZone**(`zone`): `Promise`<`void`\>

Checks the indexing status of a given zone.

**`Throws`**

If non-completed indexing state is found

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `zone` | [`Zones`](../wiki/lib.icloud.icloud-photos.query-builder.Zones) | The zone to check |

#### Returns

`Promise`<`void`\>

If indexing is successful

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:140](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L140)

___

### checkingIndexingStatus

▸ **checkingIndexingStatus**(): `Promise`<`void`\>

Checking indexing state of all available zones of the photos service (sync should only safely be performed, after indexing is completed)
Will emit READY, or ERROR

#### Returns

`Promise`<`void`\>

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:120](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L120)

___

### deleteAssets

▸ **deleteAssets**(`recordNames`): `Promise`<`void`\>

Deletes the records in the remote library

**`Remarks`**

Since the shared library currently does not support it's own directory tree / WebUI does not show pictures in folders we only do this for the primary zone, because archiving is only possible of folders

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `recordNames` | `string`[] | A list of record names that need to be deleted |

#### Returns

`Promise`<`void`\>

A Promise, that fulfils once the operation has been performed

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:607](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L607)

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

[src/lib/icloud/icloud-photos/icloud-photos.ts:587](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L587)

___

### fetchAllCPLAlbums

▸ **fetchAllCPLAlbums**(): `Promise`<[`CPLAlbum`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum)[]\>

Fetches all album records, traversing the directory tree

**`Remarks`**

Since the shared library currently does not support it's own directory tree / WebUI does not show pictures in folders we only do this for the primary zone

#### Returns

`Promise`<[`CPLAlbum`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum)[]\>

An array of all album records in the account
Since we are requesting them based on parent folder and are starting from the root folder the results array should yield: If folder A is closer to the root than folder B, the index of A is smaller than the index of B

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:276](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L276)

___

### fetchAllCPLAssetsMasters

▸ **fetchAllCPLAssetsMasters**(`parentId?`): `Promise`<[[`CPLAsset`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAsset)[], [`CPLMaster`](../wiki/lib.icloud.icloud-photos.query-parser.CPLMaster)[]]\>

Fetching all pictures associated to an album, identified by parentId

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `parentId?` | `string` | The record name of the album, if undefined all pictures will be returned |

#### Returns

`Promise`<[[`CPLAsset`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAsset)[], [`CPLMaster`](../wiki/lib.icloud.icloud-photos.query-parser.CPLMaster)[]]\>

An array of CPLMaster and CPLAsset records

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:527](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L527)

___

### fetchAllPictureRecordsForZone

▸ **fetchAllPictureRecordsForZone**(`zone`, `parentId?`): `Promise`<[`any`[], `number`]\>

Fetching all pictures associated to an album within the given zone, identified by parentId

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `zone` | [`Zones`](../wiki/lib.icloud.icloud-photos.query-builder.Zones) | Defines the zone to be used |
| `parentId?` | `string` | The record name of the album, if undefined all pictures will be returned |

#### Returns

`Promise`<[`any`[], `number`]\>

A tuple containing the plain records as returned by the backend and the expected number of assets within the album

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:505](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L505)

___

### fetchCPLAlbums

▸ **fetchCPLAlbums**(`parentId?`): `Promise`<[`CPLAlbum`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum)[]\>

Fetching a list of albums identified by their parent.

**`Remarks`**

Since the shared library currently does not support it's own directory tree / WebUI does not show pictures in folders we only do this for the primary zone

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `parentId?` | `string` | The record name of the parent folder. If parent is undefined, all albums without parent will be returned. |

#### Returns

`Promise`<[`CPLAlbum`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum)[]\>

An array of folder and album records. Unwanted folders and folder types are filtered out. Albums have their items included (as a promise)

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:355](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L355)

___

### filterAlbumRecord

▸ **filterAlbumRecord**(`record`): `void`

Filters unwanted picture records before post-processing

**`Throws`**

An error, in case the provided record should be ignored

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `record` | `any` | The record to be filtered |

#### Returns

`void`

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:328](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L328)

___

### filterPictureRecord

▸ **filterPictureRecord**(`record`, `seen`): `void`

Filters unwanted picture records before post-processing

**`Throws`**

An error, in case the provided record should be ignored

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `record` | `any` | The record to be filtered |
| `seen` | `Set`<`string`\> | An array of previously seen recordNames |

#### Returns

`void`

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:468](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L468)

___

### getPictureRecordsCountForZone

▸ **getPictureRecordsCountForZone**(`zone`, `albumId?`): `Promise`<`number`\>

Returns the number of records currently present in a given album.
This is necessary to properly handling splitting up the record requests (keeping iCloud API limitations in mind)

**`Throws`**

An error in case the count cannot be obtained

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `zone` | [`Zones`](../wiki/lib.icloud.icloud-photos.query-builder.Zones) | Defines the zone to be used |
| `albumId?` | `string` | The record name of the album, if undefined all pictures will be returned |

#### Returns

`Promise`<`number`\>

The number of assets within the given album

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:396](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L396)

___

### getReady

▸ **getReady**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

- A promise, that will resolve once this objects emits 'READY' or reject if it emits 'ERROR'

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:71](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L71)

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

[src/lib/icloud/icloud-photos/icloud-photos.ts:83](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L83)

___

### performOperation

▸ **performOperation**(`zone`, `operationType`, `fields`, `recordNames`): `Promise`<`any`[]\>

Performs a single operation with the iCloud Backend

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `zone` | [`Zones`](../wiki/lib.icloud.icloud-photos.query-builder.Zones) | Defines the zone to be used |
| `operationType` | `string` | The type of operation, that should be performed |
| `fields` | `any` | The fields to be altered |
| `recordNames` | `string`[] | The list of recordNames of the asset the operation should be performed on |

#### Returns

`Promise`<`any`[]\>

An array of records that have been altered

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:235](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L235)

___

### performQuery

▸ **performQuery**(`zone`, `recordType`, `filterBy?`, `resultsLimit?`, `desiredKeys?`): `Promise`<`any`[]\>

Performs a query against the iCloud Photos Service

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `zone` | [`Zones`](../wiki/lib.icloud.icloud-photos.query-builder.Zones) | Defines the zone to be used |
| `recordType` | `string` | The requested record type |
| `filterBy?` | `any`[] | An array of filter instructions |
| `resultsLimit?` | `number` | Results limit is maxed at 66 * 3 records (because every picture is returned three times) |
| `desiredKeys?` | `string`[] | The fields requested from the backend |

#### Returns

`Promise`<`any`[]\>

An array of records as returned by the backend

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:184](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L184)

___

### setup

▸ **setup**(): `Promise`<`void`\>

Starting iCloud Photos service, acquiring all necessary account information stored in iCloudAuth.iCloudPhotosAccount. This includes information about a shared library
Will emit SETUP_COMPLETE or ERROR

#### Returns

`Promise`<`void`\>

A promise, that will resolve once the service is available or reject in case of an error

#### Defined in

[src/lib/icloud/icloud-photos/icloud-photos.ts:96](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L96)
