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

- [downloadCCY](../wiki/lib.sync-engine.sync-engine.SyncEngine#downloadccy)
- [downloadQueue](../wiki/lib.sync-engine.sync-engine.SyncEngine#downloadqueue)
- [iCloud](../wiki/lib.sync-engine.sync-engine.SyncEngine#icloud)
- [logger](../wiki/lib.sync-engine.sync-engine.SyncEngine#logger)
- [maxRetry](../wiki/lib.sync-engine.sync-engine.SyncEngine#maxretry)
- [photosLibrary](../wiki/lib.sync-engine.sync-engine.SyncEngine#photoslibrary)

### Methods

- [addAlbum](../wiki/lib.sync-engine.sync-engine.SyncEngine#addalbum)
- [addAsset](../wiki/lib.sync-engine.sync-engine.SyncEngine#addasset)
- [checkFatalError](../wiki/lib.sync-engine.sync-engine.SyncEngine#checkfatalerror)
- [deleteAlbum](../wiki/lib.sync-engine.sync-engine.SyncEngine#deletealbum)
- [deleteAsset](../wiki/lib.sync-engine.sync-engine.SyncEngine#deleteasset)
- [diffState](../wiki/lib.sync-engine.sync-engine.SyncEngine#diffstate)
- [fetchAndLoadState](../wiki/lib.sync-engine.sync-engine.SyncEngine#fetchandloadstate)
- [prepareRetry](../wiki/lib.sync-engine.sync-engine.SyncEngine#prepareretry)
- [sync](../wiki/lib.sync-engine.sync-engine.SyncEngine#sync)
- [verifyAsset](../wiki/lib.sync-engine.sync-engine.SyncEngine#verifyasset)
- [writeAlbums](../wiki/lib.sync-engine.sync-engine.SyncEngine#writealbums)
- [writeAssets](../wiki/lib.sync-engine.sync-engine.SyncEngine#writeassets)
- [writeState](../wiki/lib.sync-engine.sync-engine.SyncEngine#writestate)
- [convertCPLAlbums](../wiki/lib.sync-engine.sync-engine.SyncEngine#convertcplalbums)
- [convertCPLAssets](../wiki/lib.sync-engine.sync-engine.SyncEngine#convertcplassets)

## Constructors

### constructor

• **new SyncEngine**(`iCloud`, `photosLibrary`, `cliOpts`)

Creates a new sync engine from the previously created objects and CLI options

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iCloud` | [`iCloud`](../wiki/lib.icloud.icloud.iCloud) | The authenticated and 'ready' iCloud connection |
| `photosLibrary` | [`PhotosLibrary`](../wiki/lib.photos-library.photos-library.PhotosLibrary) | The PhotosLibrary |
| `cliOpts` | `OptionValues` | The CLI options |

#### Overrides

EventEmitter.constructor

#### Defined in

[lib/sync-engine/sync-engine.ts:57](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L57)

## Properties

### downloadCCY

• **downloadCCY**: `number`

The number of concurent download threads

#### Defined in

[lib/sync-engine/sync-engine.ts:43](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L43)

___

### downloadQueue

• **downloadQueue**: `default`<`default`, `QueueAddOptions`\>

A queue containing all pending asset downloads, in order to limit download threads
Initialized in writeAssets()

#### Defined in

[lib/sync-engine/sync-engine.ts:39](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L39)

___

### iCloud

• **iCloud**: [`iCloud`](../wiki/lib.icloud.icloud.iCloud)

The iCloud connection

#### Defined in

[lib/sync-engine/sync-engine.ts:28](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L28)

___

### logger

• `Private` **logger**: `Logger`

Default logger for the class

#### Defined in

[lib/sync-engine/sync-engine.ts:23](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L23)

___

### maxRetry

• **maxRetry**: `number`

If the sync experiences an expected / recoverable error (e.g. after 1hr the cookies need to be refreshed), how often should the tool retry
Set this to -1 if retry should happen infinitely

#### Defined in

[lib/sync-engine/sync-engine.ts:49](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L49)

___

### photosLibrary

• **photosLibrary**: [`PhotosLibrary`](../wiki/lib.photos-library.photos-library.PhotosLibrary)

The local PhotosLibrary

#### Defined in

[lib/sync-engine/sync-engine.ts:33](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L33)

## Methods

### addAlbum

▸ `Private` **addAlbum**(`album`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `album` | [`Album`](../wiki/lib.photos-library.model.album.Album) |

#### Returns

`void`

#### Defined in

[lib/sync-engine/sync-engine.ts:352](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L352)

___

### addAsset

▸ `Private` **addAsset**(`asset`): `Promise`<`void`\>

Downloads and stores a given asset, unless file is already present on disk

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `asset` | [`Asset`](../wiki/lib.photos-library.model.asset.Asset) | The asset that needs to be downloaded |

#### Returns

`Promise`<`void`\>

A promise that resolves, once the file has been sucesfully written to disk

#### Defined in

[lib/sync-engine/sync-engine.ts:286](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L286)

___

### checkFatalError

▸ `Private` **checkFatalError**(`err`): `boolean`

Checks if a retry should happen

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `err` | `any` | An error that was thrown during 'writeState()' |

#### Returns

`boolean`

- True if a fatal error occured that should NOT be retried

#### Defined in

[lib/sync-engine/sync-engine.ts:113](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L113)

___

### deleteAlbum

▸ `Private` **deleteAlbum**(`album`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `album` | [`Album`](../wiki/lib.photos-library.model.album.Album) |

#### Returns

`void`

#### Defined in

[lib/sync-engine/sync-engine.ts:356](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L356)

___

### deleteAsset

▸ `Private` **deleteAsset**(`asset`): `Promise`<`void`\>

Deletes a given asset

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `asset` | [`Asset`](../wiki/lib.photos-library.model.asset.Asset) | The asset that needs to be deleted |

#### Returns

`Promise`<`void`\>

A promise that resolves, once the file has been deleted

#### Defined in

[lib/sync-engine/sync-engine.ts:316](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L316)

___

### diffState

▸ `Private` **diffState**(`remoteAssets`, `remoteAlbums`, `localAssets`, `localAlbums`): `Promise`<[[`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\>, [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>]\>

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

[lib/sync-engine/sync-engine.ts:196](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L196)

___

### fetchAndLoadState

▸ `Private` **fetchAndLoadState**(): `Promise`<[[`Asset`](../wiki/lib.photos-library.model.asset.Asset)[], [`Album`](../wiki/lib.photos-library.model.album.Album)[], [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\>, [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>]\>

This function fetches the remote state and loads the local state from disk

#### Returns

`Promise`<[[`Asset`](../wiki/lib.photos-library.model.asset.Asset)[], [`Album`](../wiki/lib.photos-library.model.album.Album)[], [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\>, [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>]\>

A promise that resolve once the fetch was completed, containing the remote & local state

#### Defined in

[lib/sync-engine/sync-engine.ts:169](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L169)

___

### prepareRetry

▸ `Private` **prepareRetry**(): `Promise`<`void`\>

Prepares the sync engine for a retry, by emptying the queue and refreshing iCloud cookies

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/sync-engine/sync-engine.ts:144](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L144)

___

### sync

▸ **sync**(): `Promise`<`void`\>

Performs the sync and handles all connections

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/sync-engine/sync-engine.ts:68](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L68)

___

### verifyAsset

▸ `Private` **verifyAsset**(`asset`): `boolean`

Verifies if a given Asset object is present on disk

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `asset` | [`Asset`](../wiki/lib.photos-library.model.asset.Asset) | The asset to verify |

#### Returns

`boolean`

True, if the Asset object is present on disk

#### Defined in

[lib/sync-engine/sync-engine.ts:327](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L327)

___

### writeAlbums

▸ `Private` **writeAlbums**(`processingQueue`): `Promise`<`void`\>

Writes the album changes defined in the processing queue to to disk

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `processingQueue` | [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Album`](../wiki/lib.photos-library.model.album.Album)\> | The album processing queue |

#### Returns

`Promise`<`void`\>

A promise that settles, once all album changes have been written to disk

#### Defined in

[lib/sync-engine/sync-engine.ts:339](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L339)

___

### writeAssets

▸ `Private` **writeAssets**(`processingQueue`): `Promise`<`boolean`\>

Writes the asset changes defined in the processing queue to to disk (by downloading the asset or deleting it)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `processingQueue` | [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\> | The asset processing queue |

#### Returns

`Promise`<`boolean`\>

A promise that settles, once all asset changes have been written to disk

#### Defined in

[lib/sync-engine/sync-engine.ts:266](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L266)

___

### writeState

▸ `Private` **writeState**(`assetQueue`, `albumQueue`): `Promise`<`boolean`\>

Takes the processing queues and performs the necessary actions to write them to disk

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `assetQueue` | [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\> | The queue containing assets that need to be written to, or deleted from disk |
| `albumQueue` | [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Album`](../wiki/lib.photos-library.model.album.Album)\> | The queue containing albums that need to be written to, or deleted from disk |

#### Returns

`Promise`<`boolean`\>

A promise that will settle, once the state has been written to disk

#### Defined in

[lib/sync-engine/sync-engine.ts:253](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L253)

___

### convertCPLAlbums

▸ `Static` **convertCPLAlbums**(`cplAlbums`): `Promise`<[`Album`](../wiki/lib.photos-library.model.album.Album)[]\>

Transforms a CPLAlbum into an array of Albums

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cplAlbums` | [`CPLAlbum`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum)[] | The given CPL Album |

#### Returns

`Promise`<[`Album`](../wiki/lib.photos-library.model.album.Album)[]\>

Once settled, a completely populated Album array

#### Defined in

[lib/sync-engine/sync-engine.ts:238](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L238)

___

### convertCPLAssets

▸ `Static` **convertCPLAssets**(`cplAssets`, `cplMasters`): [`Asset`](../wiki/lib.photos-library.model.asset.Asset)[]

Matches CPLAsset/CPLMaster pairs and parses their associated Asset(s)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cplAssets` | [`CPLAsset`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAsset)[] | The given asset |
| `cplMasters` | [`CPLMaster`](../wiki/lib.icloud.icloud-photos.query-parser.CPLMaster)[] | The given master |

#### Returns

[`Asset`](../wiki/lib.photos-library.model.asset.Asset)[]

An array of all containing assets

#### Defined in

[lib/sync-engine/sync-engine.ts:214](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L214)
