# Module: lib/sync-engine/helpers/write-albums-helper

## Table of contents

### Functions

- [addAlbum](../wiki/lib.sync-engine.helpers.write-albums-helper#addalbum)
- [deleteAlbum](../wiki/lib.sync-engine.helpers.write-albums-helper#deletealbum)
- [findAlbum](../wiki/lib.sync-engine.helpers.write-albums-helper#findalbum)
- [findAlbumInPath](../wiki/lib.sync-engine.helpers.write-albums-helper#findalbuminpath)
- [queueIsSorted](../wiki/lib.sync-engine.helpers.write-albums-helper#queueissorted)
- [sortQueue](../wiki/lib.sync-engine.helpers.write-albums-helper#sortqueue)
- [writeAlbums](../wiki/lib.sync-engine.helpers.write-albums-helper#writealbums)

## Functions

### addAlbum

▸ **addAlbum**(`this`, `album`): `void`

Writes the data structure of an album to disk. This includes:
  * Create a hidden folder containing the UUID
  * Create a link to the hidden folder, containing the real name of the album
  * (If possible) link correct pictures from the assetFolder to the newly created album

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `album` | [`Album`](../wiki/lib.photos-library.model.album.Album) | The album, that should be written to disk |

#### Returns

`void`

#### Defined in

[lib/sync-engine/helpers/write-albums-helper.ts:38](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/helpers/write-albums-helper.ts#L38)

___

### deleteAlbum

▸ **deleteAlbum**(`this`, `album`): `void`

This will delete an album from disk and remove all associated symlinks
Deletion will only happen if the album is 'empty'. This means it only contains symlinks or 'safe' files. Any other folder or file will result in the folder not being deleted.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `album` | [`Album`](../wiki/lib.photos-library.model.album.Album) | The album that needs to be deleted |

#### Returns

`void`

#### Defined in

[lib/sync-engine/helpers/write-albums-helper.ts:89](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/helpers/write-albums-helper.ts#L89)

___

### findAlbum

▸ **findAlbum**(`this`, `albumUUID`): `string`

Finds a given album within the photoDataDir

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `albumUUID` | `string` | The UUID of the album |

#### Returns

`string`

The full path to the album, or the empty string, if the album was not found

#### Defined in

[lib/sync-engine/helpers/write-albums-helper.ts:116](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/helpers/write-albums-helper.ts#L116)

___

### findAlbumInPath

▸ **findAlbumInPath**(`this`, `albumUUID`, `rootPath`): `string`

Finds a given album in a given path (as long as it is within the directory tree)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `albumUUID` | `string` | The UUID of the album |
| `rootPath` | `string` | The path in which the album should be searched |

#### Returns

`string`

The path to the album, relative to the provided path, or the empty string if the album could not be found, or the full path including photoDataDir, if _rootPath was undefined

#### Defined in

[lib/sync-engine/helpers/write-albums-helper.ts:128](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/helpers/write-albums-helper.ts#L128)

___

### queueIsSorted

▸ **queueIsSorted**(`this`, `albumQueue`): `boolean`

This function checks, if the provided album queue is 'in order'
Order is defined as follows: For every album in the array, its parent's index is always smaller than the index of the album (parent is 'in front' of all of its children)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `albumQueue` | [`Album`](../wiki/lib.photos-library.model.album.Album)[] | The album queue to check |

#### Returns

`boolean`

True if for every album in the array, its parent's index is always smaller than the index of the album (parent is 'in front' of all of its children)

#### Defined in

[lib/sync-engine/helpers/write-albums-helper.ts:202](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/helpers/write-albums-helper.ts#L202)

___

### sortQueue

▸ **sortQueue**(`this`, `unsortedQueue`): [`Album`](../wiki/lib.photos-library.model.album.Album)[]

This function will sort a given queue
Order is defined as follows: For every album in the array, its parent's index is never bigger than the index of the album (parent is 'in front' of all of its children)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `unsortedQueue` | [`Album`](../wiki/lib.photos-library.model.album.Album)[] | The unsorted queue |

#### Returns

[`Album`](../wiki/lib.photos-library.model.album.Album)[]

A sorted queue

#### Defined in

[lib/sync-engine/helpers/write-albums-helper.ts:175](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/helpers/write-albums-helper.ts#L175)

___

### writeAlbums

▸ **writeAlbums**(`this`, `processingQueue`): `Promise`<`void`\>

Writes the album changes defined in the processing queue to to disk

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `processingQueue` | [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Album`](../wiki/lib.photos-library.model.album.Album)\> | The album processing queue, expected to have resolved all hierarchical dependencies |

#### Returns

`Promise`<`void`\>

A promise that settles, once all album changes have been written to disk

#### Defined in

[lib/sync-engine/helpers/write-albums-helper.ts:13](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/helpers/write-albums-helper.ts#L13)
