# Module: lib/sync-engine/helpers/write-assets-helpers

## Table of contents

### Functions

- [addAsset](../wiki/lib.sync-engine.helpers.write-assets-helpers#addasset)
- [writeAssets](../wiki/lib.sync-engine.helpers.write-assets-helpers#writeassets)

## Functions

### addAsset

▸ **addAsset**(`this`, `asset`): `Promise`<`void`\>

Downloads and stores a given asset, unless file is already present on disk

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `asset` | [`Asset`](../wiki/lib.photos-library.model.asset.Asset) | The asset that needs to be downloaded |

#### Returns

`Promise`<`void`\>

A promise that resolves, once the file has been successfully written to disk

#### Defined in

[src/lib/sync-engine/helpers/write-assets-helpers.ts:30](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/sync-engine/helpers/write-assets-helpers.ts#L30)

___

### writeAssets

▸ **writeAssets**(`this`, `processingQueue`): `Promise`<`void`\>

Writes the asset changes defined in the processing queue to to disk (by downloading the asset or deleting it)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `processingQueue` | [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\> | The asset processing queue |

#### Returns

`Promise`<`void`\>

A promise that settles, once all asset changes have been written to disk

#### Defined in

[src/lib/sync-engine/helpers/write-assets-helpers.ts:12](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/sync-engine/helpers/write-assets-helpers.ts#L12)
