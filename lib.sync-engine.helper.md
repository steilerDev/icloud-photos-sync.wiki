# Module: lib/sync-engine/helper

## Table of contents

### Variables

- [SyncEngineHelper](../wiki/lib.sync-engine.helper#syncenginehelper)

## Variables

### SyncEngineHelper

• `Const` **SyncEngineHelper**: `Object`

This object exposes various static helpers required to perform a sync

#### Type declaration

| Name | Type |
| :------ | :------ |
| `compareQueueElements` | (`fullQueue`: [`Album`](../wiki/lib.photos-library.model.album.Album)[], `a`: [`Album`](../wiki/lib.photos-library.model.album.Album), `b`: [`Album`](../wiki/lib.photos-library.model.album.Album)) => `number` |
| `convertCPLAlbums` | (`cplAlbums`: [`CPLAlbum`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum)[]) => [`Album`](../wiki/lib.photos-library.model.album.Album)[] |
| `convertCPLAssets` | (`cplAssets`: [`CPLAsset`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAsset)[], `cplMasters`: [`CPLMaster`](../wiki/lib.icloud.icloud-photos.query-parser.CPLMaster)[]) => [`Asset`](../wiki/lib.photos-library.model.asset.Asset)[] |
| `getProcessingQueues` | <T\>(`remoteEntities`: [`PEntity`](../wiki/lib.photos-library.model.photos-entity.PEntity)<`T`\>[], `_localEntities`: [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<`T`\>) => [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<`T`\> |
| `resolveHierarchicalDependencies` | (`queues`: [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>, `localAlbumEntities`: [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>) => [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Album`](../wiki/lib.photos-library.model.album.Album)\> |
| `sortQueue` | (`unsortedQueue`: [`Album`](../wiki/lib.photos-library.model.album.Album)[]) => [`Album`](../wiki/lib.photos-library.model.album.Album)[] |

#### Defined in

[lib/sync-engine/helper.ts:14](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/sync-engine/helper.ts#L14)
