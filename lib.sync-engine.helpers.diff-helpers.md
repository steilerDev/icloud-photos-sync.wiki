# Module: lib/sync-engine/helpers/diff-helpers

## Table of contents

### Functions

- [getProcessingQueues](../wiki/lib.sync-engine.helpers.diff-helpers#getprocessingqueues)
- [resolveHierarchicalDependencies](../wiki/lib.sync-engine.helpers.diff-helpers#resolvehierarchicaldependencies)

## Functions

### getProcessingQueues

▸ **getProcessingQueues**<`T`\>(`this`, `remoteEntities`, `_localEntities`): [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<`T`\>

This function diffs two entity arrays (can be either Albums or Assets) and returns the corresponding processing queue

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `remoteEntities` | [`PEntity`](../wiki/lib.photos-library.model.photos-entity.PEntity)<`T`\>[] | The entities fetched from a remote state |
| `_localEntities` | [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<`T`\> | The local entities as read from disk |

#### Returns

[`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<`T`\>

A processing queue, containing the entities that needs to be deleted, added and kept. In the case of albums, this will not take hierarchical dependencies into consideration

#### Defined in

[src/lib/sync-engine/helpers/diff-helpers.ts:17](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/lib/sync-engine/helpers/diff-helpers.ts#L17)

___

### resolveHierarchicalDependencies

▸ **resolveHierarchicalDependencies**(`this`, `queues`, `localAlbumEntities`): [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>

If an ancestor (not parent) of an Album is marked for deletion, the album needs to be moved (aka deleted & added), since it did not change from a diffing perspective (same parent)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `queues` | [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Album`](../wiki/lib.photos-library.model.album.Album)\> | The album processing queue for the albums |
| `localAlbumEntities` | [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Album`](../wiki/lib.photos-library.model.album.Album)\> | The local state |

#### Returns

[`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>

Updated processing queues with resolved hierarchical dependencies, ready for processing

#### Defined in

[src/lib/sync-engine/helpers/diff-helpers.ts:48](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/lib/sync-engine/helpers/diff-helpers.ts#L48)
