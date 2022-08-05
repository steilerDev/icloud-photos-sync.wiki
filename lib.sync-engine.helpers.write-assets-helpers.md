# Module: lib/sync-engine/helpers/write-assets-helpers

## Table of contents

### Functions

- [addAsset](../wiki/lib.sync-engine.helpers.write-assets-helpers#addasset)
- [deleteAsset](../wiki/lib.sync-engine.helpers.write-assets-helpers#deleteasset)
- [verifyAsset](../wiki/lib.sync-engine.helpers.write-assets-helpers#verifyasset)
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

A promise that resolves, once the file has been sucesfully written to disk

#### Defined in

[lib/sync-engine/helpers/write-assets-helpers.ts:33](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/helpers/write-assets-helpers.ts#L33)

___

### deleteAsset

▸ **deleteAsset**(`this`, `asset`): `Promise`<`void`\>

Deletes a given asset

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `asset` | [`Asset`](../wiki/lib.photos-library.model.asset.Asset) | The asset that needs to be deleted |

#### Returns

`Promise`<`void`\>

A promise that resolves, once the file has been deleted

#### Defined in

[lib/sync-engine/helpers/write-assets-helpers.ts:63](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/helpers/write-assets-helpers.ts#L63)

___

### verifyAsset

▸ **verifyAsset**(`this`, `asset`): `boolean`

Verifies if a given Asset object is present on disk

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `asset` | [`Asset`](../wiki/lib.photos-library.model.asset.Asset) | The asset to verify |

#### Returns

`boolean`

True, if the Asset object is present on disk

#### Defined in

[lib/sync-engine/helpers/write-assets-helpers.ts:74](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/helpers/write-assets-helpers.ts#L74)

___

### writeAssets

▸ **writeAssets**(`this`, `processingQueue`): `Promise`<`void`[]\>

Writes the asset changes defined in the processing queue to to disk (by downloading the asset or deleting it)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | - |
| `processingQueue` | [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\> | The asset processing queue |

#### Returns

`Promise`<`void`[]\>

A promise that settles, once all asset changes have been written to disk

#### Defined in

[lib/sync-engine/helpers/write-assets-helpers.ts:15](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/helpers/write-assets-helpers.ts#L15)
