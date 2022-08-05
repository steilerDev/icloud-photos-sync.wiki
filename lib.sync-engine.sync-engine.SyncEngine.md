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
- [deleteAlbum](../wiki/lib.sync-engine.sync-engine.SyncEngine#deletealbum)
- [deleteAsset](../wiki/lib.sync-engine.sync-engine.SyncEngine#deleteasset)
- [downloadCCY](../wiki/lib.sync-engine.sync-engine.SyncEngine#downloadccy)
- [downloadQueue](../wiki/lib.sync-engine.sync-engine.SyncEngine#downloadqueue)
- [findAlbum](../wiki/lib.sync-engine.sync-engine.SyncEngine#findalbum)
- [findAlbumInPath](../wiki/lib.sync-engine.sync-engine.SyncEngine#findalbuminpath)
- [iCloud](../wiki/lib.sync-engine.sync-engine.SyncEngine#icloud)
- [logger](../wiki/lib.sync-engine.sync-engine.SyncEngine#logger)
- [maxRetry](../wiki/lib.sync-engine.sync-engine.SyncEngine#maxretry)
- [photosLibrary](../wiki/lib.sync-engine.sync-engine.SyncEngine#photoslibrary)
- [queueIsSorted](../wiki/lib.sync-engine.sync-engine.SyncEngine#queueissorted)
- [resolveHierarchicalDependencies](../wiki/lib.sync-engine.sync-engine.SyncEngine#resolvehierarchicaldependencies)
- [sortQueue](../wiki/lib.sync-engine.sync-engine.SyncEngine#sortqueue)
- [verifyAsset](../wiki/lib.sync-engine.sync-engine.SyncEngine#verifyasset)
- [writeAlbums](../wiki/lib.sync-engine.sync-engine.SyncEngine#writealbums)
- [writeAssets](../wiki/lib.sync-engine.sync-engine.SyncEngine#writeassets)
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

• **new SyncEngine**(`cliOpts`, `iCloud`, `photosLibrary`)

Creates a new sync engine from the previously created objects and CLI options

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cliOpts` | `OptionValues` | The CLI options |
| `iCloud` | [`iCloud`](../wiki/lib.icloud.icloud.iCloud) | The authenticated and 'ready' iCloud connection |
| `photosLibrary` | [`PhotosLibrary`](../wiki/lib.photos-library.photos-library.PhotosLibrary) | The PhotosLibrary |

#### Overrides

EventEmitter.constructor

#### Defined in

[lib/sync-engine/sync-engine.ts:59](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L59)

## Properties

### addAlbum

• `Protected` **addAlbum**: (`this`: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine), `album`: [`Album`](../wiki/lib.photos-library.model.album.Album)) => `void` = `addAlbum`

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

[lib/sync-engine/sync-engine.ts:248](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L248)

___

### addAsset

• `Protected` **addAsset**: (`this`: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine), `asset`: [`Asset`](../wiki/lib.photos-library.model.asset.Asset)) => `Promise`<`void`\> = `addAsset`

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

A promise that resolves, once the file has been sucesfully written to disk

#### Defined in

[lib/sync-engine/sync-engine.ts:240](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L240)

___

### deleteAlbum

• `Protected` **deleteAlbum**: (`this`: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine), `album`: [`Album`](../wiki/lib.photos-library.model.album.Album)) => `void` = `deleteAlbum`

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

[lib/sync-engine/sync-engine.ts:251](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L251)

___

### deleteAsset

• `Protected` **deleteAsset**: (`this`: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine), `asset`: [`Asset`](../wiki/lib.photos-library.model.asset.Asset)) => `Promise`<`void`\> = `deleteAsset`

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

[lib/sync-engine/sync-engine.ts:241](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L241)

___

### downloadCCY

• **downloadCCY**: `number`

The number of concurent download threads

#### Defined in

[lib/sync-engine/sync-engine.ts:45](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L45)

___

### downloadQueue

• **downloadQueue**: `default`<`default`, `QueueAddOptions`\>

A queue containing all pending asset downloads, in order to limit download threads
Initialized in writeAssets()

#### Defined in

[lib/sync-engine/sync-engine.ts:41](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L41)

___

### findAlbum

• `Protected` **findAlbum**: (`this`: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine), `albumUUID`: `string`) => `string` = `findAlbum`

#### Type declaration

▸ (`this`, `albumUUID`): `string`

Finds a given album within the photoDataDir

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `albumUUID` | `string` | The UUID of the album |

##### Returns

`string`

The full path to the album, or the empty string, if the album was not found

#### Defined in

[lib/sync-engine/sync-engine.ts:250](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L250)

___

### findAlbumInPath

• `Protected` **findAlbumInPath**: (`this`: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine), `albumUUID`: `string`, `rootPath`: `string`) => `string` = `findAlbumInPath`

#### Type declaration

▸ (`this`, `albumUUID`, `rootPath`): `string`

Finds a given album in a given path (as long as it is within the directory tree)

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `albumUUID` | `string` | The UUID of the album |
| `rootPath` | `string` | The path in which the album should be searched |

##### Returns

`string`

The path to the album, relative to the provided path, or the empty string if the album could not be found, or the full path including photoDataDir, if _rootPath was undefined

#### Defined in

[lib/sync-engine/sync-engine.ts:249](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L249)

___

### iCloud

• **iCloud**: [`iCloud`](../wiki/lib.icloud.icloud.iCloud)

The iCloud connection

#### Defined in

[lib/sync-engine/sync-engine.ts:30](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L30)

___

### logger

• `Protected` **logger**: `Logger`

Default logger for the class

#### Defined in

[lib/sync-engine/sync-engine.ts:25](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L25)

___

### maxRetry

• **maxRetry**: `number`

If the sync experiences an expected / recoverable error (e.g. after 1hr the cookies need to be refreshed), how often should the tool retry
Set this to -1 if retry should happen infinitely

#### Defined in

[lib/sync-engine/sync-engine.ts:51](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L51)

___

### photosLibrary

• **photosLibrary**: [`PhotosLibrary`](../wiki/lib.photos-library.photos-library.PhotosLibrary)

The local PhotosLibrary

#### Defined in

[lib/sync-engine/sync-engine.ts:35](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L35)

___

### queueIsSorted

• `Protected` **queueIsSorted**: (`this`: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine), `albumQueue`: [`Album`](../wiki/lib.photos-library.model.album.Album)[]) => `boolean` = `queueIsSorted`

#### Type declaration

▸ (`this`, `albumQueue`): `boolean`

This function checks, if the provided album queue is 'in order'
Order is defined as follows: For every album in the array, its parent's index is always smaller than the index of the album (parent is 'in front' of all of its children)

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `albumQueue` | [`Album`](../wiki/lib.photos-library.model.album.Album)[] | The album queue to check |

##### Returns

`boolean`

True if for every album in the array, its parent's index is always smaller than the index of the album (parent is 'in front' of all of its children)

#### Defined in

[lib/sync-engine/sync-engine.ts:246](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L246)

___

### resolveHierarchicalDependencies

• `Private` **resolveHierarchicalDependencies**: (`this`: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine), `queues`: [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>, `localAlbumEntities`: [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>) => [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Album`](../wiki/lib.photos-library.model.album.Album)\> = `resolveHierarchicalDependencies`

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

[lib/sync-engine/sync-engine.ts:216](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L216)

___

### sortQueue

• `Protected` **sortQueue**: (`this`: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine), `unsortedQueue`: [`Album`](../wiki/lib.photos-library.model.album.Album)[]) => [`Album`](../wiki/lib.photos-library.model.album.Album)[] = `sortQueue`

#### Type declaration

▸ (`this`, `unsortedQueue`): [`Album`](../wiki/lib.photos-library.model.album.Album)[]

This function will sort a given queue
Order is defined as follows: For every album in the array, its parent's index is never bigger than the index of the album (parent is 'in front' of all of its children)

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `unsortedQueue` | [`Album`](../wiki/lib.photos-library.model.album.Album)[] | The unsorted queue |

##### Returns

[`Album`](../wiki/lib.photos-library.model.album.Album)[]

A sorted queue

#### Defined in

[lib/sync-engine/sync-engine.ts:247](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L247)

___

### verifyAsset

• `Protected` **verifyAsset**: (`this`: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine), `asset`: [`Asset`](../wiki/lib.photos-library.model.asset.Asset)) => `boolean` = `verifyAsset`

#### Type declaration

▸ (`this`, `asset`): `boolean`

Verifies if a given Asset object is present on disk

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `asset` | [`Asset`](../wiki/lib.photos-library.model.asset.Asset) | The asset to verify |

##### Returns

`boolean`

True, if the Asset object is present on disk

#### Defined in

[lib/sync-engine/sync-engine.ts:242](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L242)

___

### writeAlbums

• `Private` **writeAlbums**: (`this`: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine), `processingQueue`: [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>) => `Promise`<`void`\> = `writeAlbums`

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

[lib/sync-engine/sync-engine.ts:245](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L245)

___

### writeAssets

• `Private` **writeAssets**: (`this`: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine), `processingQueue`: [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\>) => `Promise`<`void`[]\> = `writeAssets`

#### Type declaration

▸ (`this`, `processingQueue`): `Promise`<`void`[]\>

Writes the asset changes defined in the processing queue to to disk (by downloading the asset or deleting it)

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `processingQueue` | [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\> | The asset processing queue |

##### Returns

`Promise`<`void`[]\>

A promise that settles, once all asset changes have been written to disk

#### Defined in

[lib/sync-engine/sync-engine.ts:239](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L239)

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

[lib/sync-engine/sync-engine.ts:191](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L191)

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

[lib/sync-engine/sync-engine.ts:192](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L192)

## Methods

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

[lib/sync-engine/sync-engine.ts:115](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L115)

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

[lib/sync-engine/sync-engine.ts:202](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L202)

___

### fetchAndLoadState

▸ `Private` **fetchAndLoadState**(): `Promise`<[[`Asset`](../wiki/lib.photos-library.model.asset.Asset)[], [`Album`](../wiki/lib.photos-library.model.album.Album)[], [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\>, [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>]\>

This function fetches the remote state and loads the local state from disk

#### Returns

`Promise`<[[`Asset`](../wiki/lib.photos-library.model.asset.Asset)[], [`Album`](../wiki/lib.photos-library.model.album.Album)[], [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\>, [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>]\>

A promise that resolve once the fetch was completed, containing the remote & local state - remote album state is in order

#### Defined in

[lib/sync-engine/sync-engine.ts:171](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L171)

___

### prepareRetry

▸ `Private` **prepareRetry**(): `Promise`<`void`\>

Prepares the sync engine for a retry, by emptying the queue and refreshing iCloud cookies

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/sync-engine/sync-engine.ts:146](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L146)

___

### sync

▸ **sync**(): `Promise`<`void`\>

Performs the sync and handles all connections

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/sync-engine/sync-engine.ts:70](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L70)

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

[lib/sync-engine/sync-engine.ts:224](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/sync-engine.ts#L224)
