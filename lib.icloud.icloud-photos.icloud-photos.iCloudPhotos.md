# Class: iCloudPhotos

[lib/icloud/icloud-photos/icloud-photos](../wiki/lib.icloud.icloud-photos.icloud-photos).iCloudPhotos

This class holds connection and state with the iCloud Photos Backend and provides functions to access the data stored there

## Table of contents

### Constructors

- [constructor](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#constructor)

### Properties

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
- [performOperation](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#performoperation)
- [performQuery](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#performquery)
- [setup](../wiki/lib.icloud.icloud-photos.icloud-photos.iCloudPhotos#setup)

## Constructors

### constructor

• **new iCloudPhotos**()

Creates a new iCloud Photos Class

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:38](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L38)

## Properties

### ready

• **ready**: `Promise`<`void`\>

A promise that will resolve, once the object is ready or reject, in case there is an error

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:33](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L33)

## Methods

### buildAlbumRecordsRequest

▸ **buildAlbumRecordsRequest**(`folderId?`): `Promise`<`any`[]\>

Builds the request to receive all albums and folders for the given folder from the iCloud backend

#### Parameters

| Name | Type |
| :------ | :------ |
| `folderId?` | `string` |

#### Returns

`Promise`<`any`[]\>

A promise, that once resolved, contains all subfolders for the provided folder

**`Remarks`**

Since the shared library currently does not support it's own directory tree / WebUI does not show pictures in folders we only do this for the primary zone

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:275](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L275)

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

[lib/icloud/icloud-photos/icloud-photos.ts:382](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L382)

___

### checkIndexingStatusForZone

▸ **checkIndexingStatusForZone**(`zone`): `Promise`<`void`\>

Checks the indexing status of a given zone.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `zone` | [`Zones`](../wiki/lib.icloud.icloud-photos.query-builder.Zones) | The zone to check |

#### Returns

`Promise`<`void`\>

If indexing is successful

**`Throws`**

If non-completed indexing state is found

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:108](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L108)

___

### checkingIndexingStatus

▸ **checkingIndexingStatus**(): `Promise`<`void`\>

Checking indexing state of all available zones of the photos service (sync should only safely be performed, after indexing is completed)
 iCPSEventPhotos.READY - If indexing is completed
 iCPSEventPhotos.ERROR - If indexing is not completed - The iCPSError is provided as argument
Will emit READY, or ERROR

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:88](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L88)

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

**`Remarks`**

Since the shared library currently does not support it's own directory tree / WebUI does not show pictures in folders we only do this for the primary zone, because archiving is only possible of folders

**`Throws`**

An iCPSError, in case the records could not be deleted

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:579](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L579)

___

### downloadAsset

▸ **downloadAsset**(`asset`): `Promise`<`void`\>

Downloads an asset to the correct file location and applies relevant metadata to the file

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `asset` | [`Asset`](../wiki/lib.photos-library.model.asset.Asset) | The asset to be downloaded |

#### Returns

`Promise`<`void`\>

A promise, that resolves, once the asset has been written to disk

**`Throws`**

An error, in case the asset could not be downloaded

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:566](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L566)

___

### fetchAllCPLAlbums

▸ **fetchAllCPLAlbums**(): `Promise`<[`CPLAlbum`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum)[]\>

Fetches all album records, traversing the directory tree

#### Returns

`Promise`<[`CPLAlbum`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum)[]\>

An array of all album records in the account

**`Remarks`**

Since the shared library currently does not support it's own directory tree / WebUI does not show pictures in folders we only do this for the primary zone

**`Throws`**

An iCPSError if fetching fails

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:238](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L238)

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

**`Throws`**

An iCPSError, in case the records could not be fetched
 iCPSEventRuntimeWarning.COUNT_MISMATCH - In case the number of fetched records does not match the expected number of records -  provides the album id, number of expected assets, actual CPL Assets and actual CPL Masters

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:491](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L491)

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

[lib/icloud/icloud-photos/icloud-photos.ts:467](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L467)

___

### fetchCPLAlbums

▸ **fetchCPLAlbums**(`parentId?`): `Promise`<[`CPLAlbum`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum)[]\>

Fetching a list of albums identified by their parent.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `parentId?` | `string` | The record name of the parent folder. If parent is undefined, all albums without parent will be returned. |

#### Returns

`Promise`<[`CPLAlbum`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum)[]\>

An array of folder and album records. Unwanted folders and folder types are filtered out. Albums have their items included (as a promise)

**`Remarks`**

Since the shared library currently does not support it's own directory tree / WebUI does not show pictures in folders we only do this for the primary zone

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:317](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L317)

___

### filterAlbumRecord

▸ **filterAlbumRecord**(`record`): `void`

Filters unwanted picture records before post-processing

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `record` | `any` | The record to be filtered |

#### Returns

`void`

**`Throws`**

An iCPSError, in case the provided record should be ignored

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:290](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L290)

___

### filterPictureRecord

▸ **filterPictureRecord**(`record`, `seen`): `void`

Filters unwanted picture records before post-processing

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `record` | `any` | The record to be filtered |
| `seen` | `Set`<`string`\> | An array of previously seen recordNames |

#### Returns

`void`

**`Throws`**

An iCPSError, in case the provided record should be ignored

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:430](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L430)

___

### getPictureRecordsCountForZone

▸ **getPictureRecordsCountForZone**(`zone`, `albumId?`): `Promise`<`number`\>

Returns the number of records currently present in a given album.
This is necessary to properly handling splitting up the record requests (keeping iCloud API limitations in mind)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `zone` | [`Zones`](../wiki/lib.icloud.icloud-photos.query-builder.Zones) | Defines the zone to be used |
| `albumId?` | `string` | The record name of the album, if undefined all pictures will be returned |

#### Returns

`Promise`<`number`\>

The number of assets within the given album

**`Throws`**

An iCPSError in case the count cannot be obtained

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:358](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L358)

___

### getReady

▸ **getReady**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

- A promise, that will resolve once this objects emits 'READY' or reject if it emits 'ERROR'

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:50](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L50)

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

[lib/icloud/icloud-photos/icloud-photos.ts:198](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L198)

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

**`Throws`**

An iCPSError if the query fails

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:153](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L153)

___

### setup

▸ **setup**(): `Promise`<`void`\>

Starting iCloud Photos service, acquiring all necessary account information required to interact with the backend. This includes information about a shared library
Will emit SETUP_COMPLETE or ERROR

#### Returns

`Promise`<`void`\>

A promise, that will resolve once the service is available or reject in case of an error
 iCPSEventPhotos.SETUP_COMPLETED - Once the setup is completed
 iCPSEventPhotos.ERROR - In case of an error during setup - The iCPSError is provided as argument

#### Defined in

[lib/icloud/icloud-photos/icloud-photos.ts:65](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/icloud-photos/icloud-photos.ts#L65)
