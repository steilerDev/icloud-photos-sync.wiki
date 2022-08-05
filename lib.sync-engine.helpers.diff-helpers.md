# Module: lib/sync-engine/helpers/diff-helpers

## Table of contents

### Functions

- [resolveHierarchicalDependencies](../wiki/lib.sync-engine.helpers.diff-helpers#resolvehierarchicaldependencies)

## Functions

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

[lib/sync-engine/helpers/diff-helpers.ts:15](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/helpers/diff-helpers.ts#L15)
