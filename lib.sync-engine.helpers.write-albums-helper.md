# Module: lib/sync-engine/helpers/write-albums-helper

## Table of contents

### Functions

- [addAlbum](../wiki/lib.sync-engine.helpers.write-albums-helper#addalbum)
- [compareQueueElements](../wiki/lib.sync-engine.helpers.write-albums-helper#comparequeueelements)
- [removeAlbum](../wiki/lib.sync-engine.helpers.write-albums-helper#removealbum)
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

[src/lib/sync-engine/helpers/write-albums-helper.ts:40](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/sync-engine/helpers/write-albums-helper.ts#L40)

___

### compareQueueElements

▸ **compareQueueElements**(`fullQueue`, `a`, `b`): `number`

Compares two queue elements, based on the specification of compareFn of Array.sort

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `fullQueue` | [`Album`](../wiki/lib.photos-library.model.album.Album)[] | The full queue necessary to check for ancestors |
| `a` | [`Album`](../wiki/lib.photos-library.model.album.Album) | The first element |
| `b` | [`Album`](../wiki/lib.photos-library.model.album.Album) | The second element |

#### Returns

`number`

- Returns a negative value if the first element is less than the second element, zero if they're equal, and a positive value otherwise.

#### Defined in

[src/lib/sync-engine/helpers/write-albums-helper.ts:112](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/sync-engine/helpers/write-albums-helper.ts#L112)

___

### removeAlbum

▸ **removeAlbum**(`this`, `album`): `void`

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

[src/lib/sync-engine/helpers/write-albums-helper.ts:71](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/sync-engine/helpers/write-albums-helper.ts#L71)

___

### sortQueue

▸ **sortQueue**(`this`, `unsortedQueue`): [`Album`](../wiki/lib.photos-library.model.album.Album)[]

This function will sort a given queue. The sort is performed on a copy of the array, referencing the same objects.
Order is defined as follows: For every album in the array, its parent's index (if exists) is always smaller than the index of the album (parent is 'in front' of all of its children)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `unsortedQueue` | [`Album`](../wiki/lib.photos-library.model.album.Album)[] | The unsorted queue. |

#### Returns

[`Album`](../wiki/lib.photos-library.model.album.Album)[]

A sorted queue

#### Defined in

[src/lib/sync-engine/helpers/write-albums-helper.ts:101](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/sync-engine/helpers/write-albums-helper.ts#L101)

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

[src/lib/sync-engine/helpers/write-albums-helper.ts:13](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/sync-engine/helpers/write-albums-helper.ts#L13)
