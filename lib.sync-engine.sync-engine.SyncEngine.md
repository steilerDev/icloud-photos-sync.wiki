# Class: SyncEngine

[lib/sync-engine/sync-engine](../wiki/lib.sync-engine.sync-engine).SyncEngine

This class handles the photos sync

## Table of contents

### Constructors

- [constructor](../wiki/lib.sync-engine.sync-engine.SyncEngine#constructor)

### Properties

- [icloud](../wiki/lib.sync-engine.sync-engine.SyncEngine#icloud)
- [photosLibrary](../wiki/lib.sync-engine.sync-engine.SyncEngine#photoslibrary)

### Methods

- [addAlbum](../wiki/lib.sync-engine.sync-engine.SyncEngine#addalbum)
- [addAsset](../wiki/lib.sync-engine.sync-engine.SyncEngine#addasset)
- [diffState](../wiki/lib.sync-engine.sync-engine.SyncEngine#diffstate)
- [fetchAndLoadState](../wiki/lib.sync-engine.sync-engine.SyncEngine#fetchandloadstate)
- [removeAlbum](../wiki/lib.sync-engine.sync-engine.SyncEngine#removealbum)
- [sync](../wiki/lib.sync-engine.sync-engine.SyncEngine#sync)
- [writeAlbums](../wiki/lib.sync-engine.sync-engine.SyncEngine#writealbums)
- [writeAssets](../wiki/lib.sync-engine.sync-engine.SyncEngine#writeassets)
- [writeState](../wiki/lib.sync-engine.sync-engine.SyncEngine#writestate)

## Constructors

### constructor

• **new SyncEngine**(`icloud`, `photosLibrary`)

Creates a new sync engine from the previously created objects and CLI options

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `icloud` | [`iCloud`](../wiki/lib.icloud.icloud.iCloud) | The iCloud object |
| `photosLibrary` | [`PhotosLibrary`](../wiki/lib.photos-library.photos-library.PhotosLibrary) | The photos library object |

#### Defined in

[lib/sync-engine/sync-engine.ts:32](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/sync-engine/sync-engine.ts#L32)

## Properties

### icloud

• **icloud**: [`iCloud`](../wiki/lib.icloud.icloud.iCloud)

The iCloud connection

#### Defined in

[lib/sync-engine/sync-engine.ts:20](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/sync-engine/sync-engine.ts#L20)

___

### photosLibrary

• **photosLibrary**: [`PhotosLibrary`](../wiki/lib.photos-library.photos-library.PhotosLibrary)

The local PhotosLibrary

#### Defined in

[lib/sync-engine/sync-engine.ts:25](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/sync-engine/sync-engine.ts#L25)

## Methods

### addAlbum

▸ **addAlbum**(`album`): `void`

Writes the data structure of an album to disk. This includes:
  * Create a hidden folder containing the UUID
  * Create a link to the hidden folder, containing the real name of the album
  * (If possible) link correct pictures from the assetFolder to the newly created album

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `album` | [`Album`](../wiki/lib.photos-library.model.album.Album) | The album, that should be written to disk |

#### Returns

`void`

**`Throws`**

An iCPSError, if an archived album could not be retrieved from the stash
 iCPSEventRuntimeWarning.WRITE_ALBUM_ERROR - When an error occurs while writing the album to disk - The first argument is the iCPSError, the second argument is the album

#### Defined in

[lib/sync-engine/sync-engine.ts:227](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/sync-engine/sync-engine.ts#L227)

___

### addAsset

▸ **addAsset**(`asset`): `Promise`<`void`\>

Downloads and stores a given asset, unless file is already present on disk

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `asset` | [`Asset`](../wiki/lib.photos-library.model.asset.Asset) | The asset that needs to be downloaded |

#### Returns

`Promise`<`void`\>

A promise that resolves, once the file has been successfully written to disk
 iCPSEventSyncEngine.WRITE_ASSET_COMPLETED - When the asset has been written to disk - The first argument is the name of the asset
 iCPSEventRuntimeWarning.WRITE_ASSET_ERROR - When an error occurs while writing the asset to disk - The first argument is the error, the second argument is the asset

#### Defined in

[lib/sync-engine/sync-engine.ts:180](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/sync-engine/sync-engine.ts#L180)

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
 iCPSEventSyncEngine.DIFF - When the diff starts
 iCPSEventSyncEngine.DIFF_COMPLETED - When the diff is done

#### Defined in

[lib/sync-engine/sync-engine.ts:117](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/sync-engine/sync-engine.ts#L117)

___

### fetchAndLoadState

▸ **fetchAndLoadState**(): `Promise`<[[`Asset`](../wiki/lib.photos-library.model.asset.Asset)[], [`Album`](../wiki/lib.photos-library.model.album.Album)[], [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\>, [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>]\>

This function fetches the remote state and loads the local state from disk

#### Returns

`Promise`<[[`Asset`](../wiki/lib.photos-library.model.asset.Asset)[], [`Album`](../wiki/lib.photos-library.model.album.Album)[], [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\>, [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>]\>

A promise that resolve once the fetch was completed, containing the remote & local state - remote album state is in order
 iCPSEventSyncEngine.FETCH_N_LOAD - When the fetch & load starts
 iCPSEventSyncEngine.FETCH_N_LOAD_COMPLETED - When the fetch & load is done - The first argument is the amount of remote assets, the second argument is the amount of remote albums, the third argument is the amount of local assets, the fourth argument is the amount of local albums

#### Defined in

[lib/sync-engine/sync-engine.ts:92](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/sync-engine/sync-engine.ts#L92)

___

### removeAlbum

▸ **removeAlbum**(`album`): `void`

This will delete an album from disk and remove all associated symlinks
Deletion will only happen if the album is 'empty'. This means it only contains symlinks or 'safe' files. Any other folder or file will result in the folder not being deleted.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `album` | [`Album`](../wiki/lib.photos-library.model.album.Album) | The album that needs to be deleted |

#### Returns

`void`

**`Throws`**

An iCPSError, if an archived album could not be stashed
 iCPSEventRuntimeWarning.WRITE_ALBUM_ERROR - When an error occurs while writing the album to disk - The first argument is the iCPSError, the second argument is the album

#### Defined in

[lib/sync-engine/sync-engine.ts:257](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/sync-engine/sync-engine.ts#L257)

___

### sync

▸ **sync**(): `Promise`<[[`Asset`](../wiki/lib.photos-library.model.asset.Asset)[], [`Album`](../wiki/lib.photos-library.model.album.Album)[]]\>

Performs the sync and handles all connections and retries

#### Returns

`Promise`<[[`Asset`](../wiki/lib.photos-library.model.asset.Asset)[], [`Album`](../wiki/lib.photos-library.model.album.Album)[]]\>

A tuple consisting of assets and albums as fetched from the remote state. It can be assumed that this reflects the local state (given a warning free execution of the sync)

**`Throws`**

An iCPSError, in case the sync could not be completed within the amount of allowed retries
 iCPSEventSyncEngine.START - When the sync starts
 iCPSEventSyncEngine.DONE - When the sync is done
 iCPSEventSyncEngine.RETRY - When the sync is retried - The first argument is the retry count, the second argument is the error that caused the retry

#### Defined in

[lib/sync-engine/sync-engine.ts:46](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/sync-engine/sync-engine.ts#L46)

___

### writeAlbums

▸ **writeAlbums**(`processingQueue`): `Promise`<`void`\>

Writes the album changes defined in the processing queue to to disk

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `processingQueue` | [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Album`](../wiki/lib.photos-library.model.album.Album)\> | The album processing queue, expected to have resolved all hierarchical dependencies |

#### Returns

`Promise`<`void`\>

A promise that settles, once all album changes have been written to disk

#### Defined in

[lib/sync-engine/sync-engine.ts:198](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/sync-engine/sync-engine.ts#L198)

___

### writeAssets

▸ **writeAssets**(`processingQueue`): `Promise`<`void`\>

Writes the asset changes defined in the processing queue to to disk (by downloading the asset or deleting it)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `processingQueue` | [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\> | The asset processing queue |

#### Returns

`Promise`<`void`\>

A promise that settles, once all asset changes have been written to disk

#### Defined in

[lib/sync-engine/sync-engine.ts:161](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/sync-engine/sync-engine.ts#L161)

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
 iCPSEventSyncEngine.WRITE - When the write starts
 iCPSEventSyncEngine.WRITE_ASSETS - When the write of assets starts - The first argument is the amount of assets that need to be delete, the second argument is the amount of assets that need to be added, the third argument is the amount of assets that will be kept
 iCPSEventSyncEngine.WRITE_ASSETS_COMPLETED - When the write of assets is done
 iCPSEventSyncEngine.WRITE_ALBUMS - When the write of albums starts - The first argument is the amount of albums that need to be delete, the second argument is the amount of albums that need to be added, the third argument is the amount of albums that will be kept
 iCPSEventSyncEngine.WRITE_ALBUMS_COMPLETED - When the write of albums is done
 iCPSEventSyncEngine.WRITE_COMPLETED - When the write is done

#### Defined in

[lib/sync-engine/sync-engine.ts:141](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/sync-engine/sync-engine.ts#L141)
