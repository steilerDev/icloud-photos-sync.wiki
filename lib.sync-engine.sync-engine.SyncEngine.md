# Class: SyncEngine

[lib/sync-engine/sync-engine](../wiki/lib.sync-engine.sync-engine).SyncEngine

This class handles the photos sync

## Hierarchy

- `EventEmitter`

  ↳ **`SyncEngine`**

## Table of contents

### Constructors

- [constructor](../wiki/lib.sync-engine.sync-engine.SyncEngine#constructor)

### Properties

- [addAlbum](../wiki/lib.sync-engine.sync-engine.SyncEngine#addalbum)
- [addAsset](../wiki/lib.sync-engine.sync-engine.SyncEngine#addasset)
- [downloadCCY](../wiki/lib.sync-engine.sync-engine.SyncEngine#downloadccy)
- [downloadQueue](../wiki/lib.sync-engine.sync-engine.SyncEngine#downloadqueue)
- [getProcessingQueues](../wiki/lib.sync-engine.sync-engine.SyncEngine#getprocessingqueues)
- [icloud](../wiki/lib.sync-engine.sync-engine.SyncEngine#icloud)
- [logger](../wiki/lib.sync-engine.sync-engine.SyncEngine#logger)
- [maxRetry](../wiki/lib.sync-engine.sync-engine.SyncEngine#maxretry)
- [photosLibrary](../wiki/lib.sync-engine.sync-engine.SyncEngine#photoslibrary)
- [removeAlbum](../wiki/lib.sync-engine.sync-engine.SyncEngine#removealbum)
- [removeAsset](../wiki/lib.sync-engine.sync-engine.SyncEngine#removeasset)
- [resolveHierarchicalDependencies](../wiki/lib.sync-engine.sync-engine.SyncEngine#resolvehierarchicaldependencies)
- [sortQueue](../wiki/lib.sync-engine.sync-engine.SyncEngine#sortqueue)
- [writeAlbums](../wiki/lib.sync-engine.sync-engine.SyncEngine#writealbums)
- [writeAssets](../wiki/lib.sync-engine.sync-engine.SyncEngine#writeassets)
- [compareQueueElements](../wiki/lib.sync-engine.sync-engine.SyncEngine#comparequeueelements)
- [convertCPLAlbums](../wiki/lib.sync-engine.sync-engine.SyncEngine#convertcplalbums)
- [convertCPLAssets](../wiki/lib.sync-engine.sync-engine.SyncEngine#convertcplassets)

### Methods

- [checkFatalError](../wiki/lib.sync-engine.sync-engine.SyncEngine#checkfatalerror)
- [diffState](../wiki/lib.sync-engine.sync-engine.SyncEngine#diffstate)
- [fetchAndLoadState](../wiki/lib.sync-engine.sync-engine.SyncEngine#fetchandloadstate)
- [prepareRetry](../wiki/lib.sync-engine.sync-engine.SyncEngine#prepareretry)
- [sync](../wiki/lib.sync-engine.sync-engine.SyncEngine#sync)
- [writeState](../wiki/lib.sync-engine.sync-engine.SyncEngine#writestate)

## Constructors

### constructor

• **new SyncEngine**(`app`)

Creates a new sync engine from the previously created objects and CLI options

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `app` | [`SyncApp`](../wiki/app.icloud-app.SyncApp) | The application object, holding references to the iCloud object, the Photos Library object and CLI options |

#### Overrides

EventEmitter.constructor

#### Defined in

[src/lib/sync-engine/sync-engine.ts:59](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L59)

## Properties

### addAlbum

• **addAlbum**: (`this`: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine), `album`: [`Album`](../wiki/lib.photos-library.model.album.Album)) => `void` = `addAlbum`

#### Type declaration

▸ (`this`, `album`): `void`

Writes the data structure of an album to disk. This includes:
  * Create a hidden folder containing the UUID
  * Create a link to the hidden folder, containing the real name of the album
  * (If possible) link correct pictures from the assetFolder to the newly created album

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `album` | [`Album`](../wiki/lib.photos-library.model.album.Album) | The album, that should be written to disk |

##### Returns

`void`

#### Defined in

[src/lib/sync-engine/sync-engine.ts:234](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L234)

___

### addAsset

• **addAsset**: (`this`: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine), `asset`: [`Asset`](../wiki/lib.photos-library.model.asset.Asset)) => `Promise`<`void`\> = `addAsset`

#### Type declaration

▸ (`this`, `asset`): `Promise`<`void`\>

Downloads and stores a given asset, unless file is already present on disk

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `asset` | [`Asset`](../wiki/lib.photos-library.model.asset.Asset) | The asset that needs to be downloaded |

##### Returns

`Promise`<`void`\>

A promise that resolves, once the file has been successfully written to disk

#### Defined in

[src/lib/sync-engine/sync-engine.ts:227](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L227)

___

### downloadCCY

• **downloadCCY**: `number`

The number of concurrent download threads

#### Defined in

[src/lib/sync-engine/sync-engine.ts:47](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L47)

___

### downloadQueue

• **downloadQueue**: `default`<`default`, `QueueAddOptions`\>

A queue containing all pending asset downloads, in order to limit download threads
Initialized in writeAssets()

#### Defined in

[src/lib/sync-engine/sync-engine.ts:43](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L43)

___

### getProcessingQueues

• **getProcessingQueues**: <T\>(`this`: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine), `remoteEntities`: [`PEntity`](../wiki/lib.photos-library.model.photos-entity.PEntity)<`T`\>[], `_localEntities`: [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<`T`\>) => [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<`T`\> = `getProcessingQueues`

#### Type declaration

▸ <`T`\>(`this`, `remoteEntities`, `_localEntities`): [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<`T`\>

This function diffs two entity arrays (can be either Albums or Assets) and returns the corresponding processing queue

##### Type parameters

| Name |
| :------ |
| `T` |

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `remoteEntities` | [`PEntity`](../wiki/lib.photos-library.model.photos-entity.PEntity)<`T`\>[] | The entities fetched from a remote state |
| `_localEntities` | [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<`T`\> | The local entities as read from disk |

##### Returns

[`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<`T`\>

A processing queue, containing the entities that needs to be deleted, added and kept. In the case of albums, this will not take hierarchical dependencies into consideration

#### Defined in

[src/lib/sync-engine/sync-engine.ts:197](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L197)

___

### icloud

• **icloud**: [`iCloud`](../wiki/lib.icloud.icloud.iCloud)

The iCloud connection

#### Defined in

[src/lib/sync-engine/sync-engine.ts:32](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L32)

___

### logger

• `Protected` **logger**: `Logger`

Default logger for the class

#### Defined in

[src/lib/sync-engine/sync-engine.ts:27](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L27)

___

### maxRetry

• **maxRetry**: `number`

If the sync experiences an expected / recoverable error (e.g. after 1hr the cookies need to be refreshed), how often should the tool retry
Set this to -1 if retry should happen infinitely

#### Defined in

[src/lib/sync-engine/sync-engine.ts:53](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L53)

___

### photosLibrary

• **photosLibrary**: [`PhotosLibrary`](../wiki/lib.photos-library.photos-library.PhotosLibrary)

The local PhotosLibrary

#### Defined in

[src/lib/sync-engine/sync-engine.ts:37](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L37)

___

### removeAlbum

• **removeAlbum**: (`this`: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine), `album`: [`Album`](../wiki/lib.photos-library.model.album.Album)) => `void` = `removeAlbum`

#### Type declaration

▸ (`this`, `album`): `void`

This will delete an album from disk and remove all associated symlinks
Deletion will only happen if the album is 'empty'. This means it only contains symlinks or 'safe' files. Any other folder or file will result in the folder not being deleted.

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `album` | [`Album`](../wiki/lib.photos-library.model.album.Album) | The album that needs to be deleted |

##### Returns

`void`

#### Defined in

[src/lib/sync-engine/sync-engine.ts:235](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L235)

___

### removeAsset

• **removeAsset**: (`this`: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine), `asset`: [`Asset`](../wiki/lib.photos-library.model.asset.Asset)) => `Promise`<`void`\> = `removeAsset`

#### Type declaration

▸ (`this`, `asset`): `Promise`<`void`\>

Deletes a given asset

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `asset` | [`Asset`](../wiki/lib.photos-library.model.asset.Asset) | The asset that needs to be deleted |

##### Returns

`Promise`<`void`\>

A promise that resolves, once the file has been deleted

#### Defined in

[src/lib/sync-engine/sync-engine.ts:228](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L228)

___

### resolveHierarchicalDependencies

• **resolveHierarchicalDependencies**: (`this`: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine), `queues`: [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>, `localAlbumEntities`: [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>) => [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Album`](../wiki/lib.photos-library.model.album.Album)\> = `resolveHierarchicalDependencies`

#### Type declaration

▸ (`this`, `queues`, `localAlbumEntities`): [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>

If an ancestor (not parent) of an Album is marked for deletion, the album needs to be moved (aka deleted & added), since it did not change from a diffing perspective (same parent)

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `queues` | [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Album`](../wiki/lib.photos-library.model.album.Album)\> | The album processing queue for the albums |
| `localAlbumEntities` | [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Album`](../wiki/lib.photos-library.model.album.Album)\> | The local state |

##### Returns

[`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>

Updated processing queues with resolved hierarchical dependencies, ready for processing

#### Defined in

[src/lib/sync-engine/sync-engine.ts:196](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L196)

___

### sortQueue

• **sortQueue**: (`this`: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine), `unsortedQueue`: [`Album`](../wiki/lib.photos-library.model.album.Album)[]) => [`Album`](../wiki/lib.photos-library.model.album.Album)[] = `sortQueue`

#### Type declaration

▸ (`this`, `unsortedQueue`): [`Album`](../wiki/lib.photos-library.model.album.Album)[]

This function will sort a given queue. The sort is performed on a copy of the array, referencing the same objects.
Order is defined as follows: For every album in the array, its parent's index (if exists) is always smaller than the index of the album (parent is 'in front' of all of its children)

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `unsortedQueue` | [`Album`](../wiki/lib.photos-library.model.album.Album)[] | The unsorted queue. |

##### Returns

[`Album`](../wiki/lib.photos-library.model.album.Album)[]

A sorted queue

#### Defined in

[src/lib/sync-engine/sync-engine.ts:232](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L232)

___

### writeAlbums

• **writeAlbums**: (`this`: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine), `processingQueue`: [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>) => `Promise`<`void`\> = `writeAlbums`

#### Type declaration

▸ (`this`, `processingQueue`): `Promise`<`void`\>

Writes the album changes defined in the processing queue to to disk

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `processingQueue` | [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Album`](../wiki/lib.photos-library.model.album.Album)\> | The album processing queue, expected to have resolved all hierarchical dependencies |

##### Returns

`Promise`<`void`\>

A promise that settles, once all album changes have been written to disk

#### Defined in

[src/lib/sync-engine/sync-engine.ts:231](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L231)

___

### writeAssets

• **writeAssets**: (`this`: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine), `processingQueue`: [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\>) => `Promise`<`void`\> = `writeAssets`

#### Type declaration

▸ (`this`, `processingQueue`): `Promise`<`void`\>

Writes the asset changes defined in the processing queue to to disk (by downloading the asset or deleting it)

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `processingQueue` | [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\> | The asset processing queue |

##### Returns

`Promise`<`void`\>

A promise that settles, once all asset changes have been written to disk

#### Defined in

[src/lib/sync-engine/sync-engine.ts:226](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L226)

___

### compareQueueElements

▪ `Static` **compareQueueElements**: (`fullQueue`: [`Album`](../wiki/lib.photos-library.model.album.Album)[], `a`: [`Album`](../wiki/lib.photos-library.model.album.Album), `b`: [`Album`](../wiki/lib.photos-library.model.album.Album)) => `number` = `compareQueueElements`

#### Type declaration

▸ (`fullQueue`, `a`, `b`): `number`

Compares two queue elements, based on the specification of compareFn of Array.sort

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `fullQueue` | [`Album`](../wiki/lib.photos-library.model.album.Album)[] | The full queue necessary to check for ancestors |
| `a` | [`Album`](../wiki/lib.photos-library.model.album.Album) | The first element |
| `b` | [`Album`](../wiki/lib.photos-library.model.album.Album) | The second element |

##### Returns

`number`

- Returns a negative value if the first element is less than the second element, zero if they're equal, and a positive value otherwise.

#### Defined in

[src/lib/sync-engine/sync-engine.ts:233](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L233)

___

### convertCPLAlbums

▪ `Static` **convertCPLAlbums**: (`cplAlbums`: [`CPLAlbum`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum)[]) => `Promise`<[`Album`](../wiki/lib.photos-library.model.album.Album)[]\> = `convertCPLAlbums`

#### Type declaration

▸ (`cplAlbums`): `Promise`<[`Album`](../wiki/lib.photos-library.model.album.Album)[]\>

Transforms a CPLAlbum into an array of Albums

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cplAlbums` | [`CPLAlbum`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum)[] | The given CPL Album |

##### Returns

`Promise`<[`Album`](../wiki/lib.photos-library.model.album.Album)[]\>

Once settled, a completely populated Album array

#### Defined in

[src/lib/sync-engine/sync-engine.ts:172](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L172)

___

### convertCPLAssets

▪ `Static` **convertCPLAssets**: (`cplAssets`: [`CPLAsset`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAsset)[], `cplMasters`: [`CPLMaster`](../wiki/lib.icloud.icloud-photos.query-parser.CPLMaster)[]) => [`Asset`](../wiki/lib.photos-library.model.asset.Asset)[] = `convertCPLAssets`

#### Type declaration

▸ (`cplAssets`, `cplMasters`): [`Asset`](../wiki/lib.photos-library.model.asset.Asset)[]

Matches CPLAsset/CPLMaster pairs and parses their associated Asset(s)

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cplAssets` | [`CPLAsset`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAsset)[] | The given asset |
| `cplMasters` | [`CPLMaster`](../wiki/lib.icloud.icloud-photos.query-parser.CPLMaster)[] | The given master |

##### Returns

[`Asset`](../wiki/lib.photos-library.model.asset.Asset)[]

An array of all containing assets

#### Defined in

[src/lib/sync-engine/sync-engine.ts:173](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L173)

## Methods

### checkFatalError

▸ **checkFatalError**(`err`): `boolean`

Checks if a given AxiosError can be seen as 'fatal' in the context of a sync

**`Throws`**

If a fatal error occurred that should NOT be retried

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `err` | `any` | An error that was thrown during 'writeState()' |

#### Returns

`boolean`

#### Defined in

[src/lib/sync-engine/sync-engine.ts:106](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L106)

___

### diffState

▸ **diffState**(`remoteAssets`, `remoteAlbums`, `localAssets`, `localAlbums`): `Promise`<[[`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\>, [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>]\>

This function diffs the provided local state with the given remote state

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `remoteAssets` | [`Asset`](../wiki/lib.photos-library.model.asset.Asset)[] | An array of all remote assets |
| `remoteAlbums` | [`Album`](../wiki/lib.photos-library.model.album.Album)[] | An array of all remote albums |
| `localAssets` | [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\> | A list of local assets |
| `localAlbums` | [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Album`](../wiki/lib.photos-library.model.album.Album)\> | A list of local albums |

#### Returns

`Promise`<[[`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\>, [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>]\>

A promise that, once resolved, will contain processing queues that can be used in order to sync the remote state.

#### Defined in

[src/lib/sync-engine/sync-engine.ts:183](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L183)

___

### fetchAndLoadState

▸ **fetchAndLoadState**(): `Promise`<[[`Asset`](../wiki/lib.photos-library.model.asset.Asset)[], [`Album`](../wiki/lib.photos-library.model.album.Album)[], [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\>, [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>]\>

This function fetches the remote state and loads the local state from disk

#### Returns

`Promise`<[[`Asset`](../wiki/lib.photos-library.model.asset.Asset)[], [`Album`](../wiki/lib.photos-library.model.album.Album)[], [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\>, [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>]\>

A promise that resolve once the fetch was completed, containing the remote & local state - remote album state is in order

#### Defined in

[src/lib/sync-engine/sync-engine.ts:156](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L156)

___

### prepareRetry

▸ **prepareRetry**(): `Promise`<`void`\>

Prepares the sync engine for a retry, by emptying the queue and refreshing iCloud cookies

#### Returns

`Promise`<`void`\>

#### Defined in

[src/lib/sync-engine/sync-engine.ts:131](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L131)

___

### sync

▸ **sync**(): `Promise`<[[`Asset`](../wiki/lib.photos-library.model.asset.Asset)[], [`Album`](../wiki/lib.photos-library.model.album.Album)[]]\>

Performs the sync and handles all connections

#### Returns

`Promise`<[[`Asset`](../wiki/lib.photos-library.model.asset.Asset)[], [`Album`](../wiki/lib.photos-library.model.album.Album)[]]\>

A list of assets as fetched from the remote state. It can be assumed that this reflects the local state (given a warning free execution of the sync)

#### Defined in

[src/lib/sync-engine/sync-engine.ts:71](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L71)

___

### writeState

▸ **writeState**(`assetQueue`, `albumQueue`): `Promise`<`void`\>

Takes the processing queues and performs the necessary actions to write them to disk

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `assetQueue` | [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\> | The queue containing assets that need to be written to, or deleted from disk |
| `albumQueue` | [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Album`](../wiki/lib.photos-library.model.album.Album)\> | The queue containing albums that need to be written to, or deleted from disk |

#### Returns

`Promise`<`void`\>

A promise that will settle, once the state has been written to disk

#### Defined in

[src/lib/sync-engine/sync-engine.ts:205](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/sync-engine/sync-engine.ts#L205)
