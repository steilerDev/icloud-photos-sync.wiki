# Class: ArchiveEngine

[lib/archive-engine/archive-engine](../wiki/lib.archive-engine.archive-engine).ArchiveEngine

## Hierarchy

- `EventEmitter`

  ↳ **`ArchiveEngine`**

## Table of contents

### Constructors

- [constructor](../wiki/lib.archive-engine.archive-engine.ArchiveEngine#constructor)

### Properties

- [icloud](../wiki/lib.archive-engine.archive-engine.ArchiveEngine#icloud)
- [logger](../wiki/lib.archive-engine.archive-engine.ArchiveEngine#logger)
- [photosLibrary](../wiki/lib.archive-engine.archive-engine.ArchiveEngine#photoslibrary)
- [remoteDelete](../wiki/lib.archive-engine.archive-engine.ArchiveEngine#remotedelete)

### Methods

- [archivePath](../wiki/lib.archive-engine.archive-engine.ArchiveEngine#archivepath)
- [persistAsset](../wiki/lib.archive-engine.archive-engine.ArchiveEngine#persistasset)
- [prepareForRemoteDeletion](../wiki/lib.archive-engine.archive-engine.ArchiveEngine#prepareforremotedeletion)

## Constructors

### constructor

• **new ArchiveEngine**(`app`)

Creates a new Archive Engine object

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `app` | [`ArchiveApp`](../wiki/app.icloud-app.ArchiveApp) | The application holding references to necessary objects (iCloud connection, Photos Library & CLI options) |

#### Overrides

EventEmitter.constructor

#### Defined in

[src/lib/archive-engine/archive-engine.ts:40](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/archive-engine/archive-engine.ts#L40)

## Properties

### icloud

• **icloud**: [`iCloud`](../wiki/lib.icloud.icloud.iCloud)

The remote iCloud connection

#### Defined in

[src/lib/archive-engine/archive-engine.ts:34](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/archive-engine/archive-engine.ts#L34)

___

### logger

• `Protected` **logger**: `Logger`

Default logger for the class

#### Defined in

[src/lib/archive-engine/archive-engine.ts:19](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/archive-engine/archive-engine.ts#L19)

___

### photosLibrary

• **photosLibrary**: [`PhotosLibrary`](../wiki/lib.photos-library.photos-library.PhotosLibrary)

The local photos library

#### Defined in

[src/lib/archive-engine/archive-engine.ts:29](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/archive-engine/archive-engine.ts#L29)

___

### remoteDelete

• **remoteDelete**: `boolean`

True if remote assets should be deleted upon archiving

#### Defined in

[src/lib/archive-engine/archive-engine.ts:24](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/archive-engine/archive-engine.ts#L24)

## Methods

### archivePath

▸ **archivePath**(`archivePath`, `assetList`): `Promise`<`void`\>

This will archive an Album stored in the given location and delete it's remote representation, if remoteDelete is set

**`Remarks`**

This function expects the asset to be located in the primary zone - shared assets in folders is currently not supported by the api

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `archivePath` | `string` | The path to the local album. The named path is expected. |
| `assetList` | [`Asset`](../wiki/lib.photos-library.model.asset.Asset)[] | The current remote asset list |

#### Returns

`Promise`<`void`\>

A Promise, that resolves once the path has been archived

#### Defined in

[src/lib/archive-engine/archive-engine.ts:54](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/archive-engine/archive-engine.ts#L54)

___

### persistAsset

▸ **persistAsset**(`assetPath`, `archivedAssetPath`): `Promise`<`void`\>

Persists a locally cached asset in the proper folder - applying original files m & a times accordingly

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `assetPath` | `string` | Path to the assets file path in the Assets folder |
| `archivedAssetPath` | `string` | The target path of the asset (with filename) |

#### Returns

`Promise`<`void`\>

A Promise that resolves, once the file has been copied

#### Defined in

[src/lib/archive-engine/archive-engine.ts:124](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/archive-engine/archive-engine.ts#L124)

___

### prepareForRemoteDeletion

▸ **prepareForRemoteDeletion**(`assetPath`, `assetList`): `string`

Prepares the asset for deletion

**`Throws`**

An ArchiveWarning if loading fails

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `assetPath` | `string` | The path to the assets location in the Assets folder |
| `assetList` | [`Asset`](../wiki/lib.photos-library.model.asset.Asset)[] | A full list of all remote assets |

#### Returns

`string`

A string containing the asset's recordName or undefined, if the asset should not be deleted

#### Defined in

[src/lib/archive-engine/archive-engine.ts:140](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/archive-engine/archive-engine.ts#L140)
