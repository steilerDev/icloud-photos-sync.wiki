# Class: ArchiveEngine

[lib/archive-engine/archive-engine](../wiki/lib.archive-engine.archive-engine).ArchiveEngine

This class handles the archiving of albums

## Table of contents

### Constructors

- [constructor](../wiki/lib.archive-engine.archive-engine.ArchiveEngine#constructor)

### Properties

- [icloud](../wiki/lib.archive-engine.archive-engine.ArchiveEngine#icloud)
- [photosLibrary](../wiki/lib.archive-engine.archive-engine.ArchiveEngine#photoslibrary)

### Methods

- [archivePath](../wiki/lib.archive-engine.archive-engine.ArchiveEngine#archivepath)
- [persistAsset](../wiki/lib.archive-engine.archive-engine.ArchiveEngine#persistasset)
- [prepareForRemoteDeletion](../wiki/lib.archive-engine.archive-engine.ArchiveEngine#prepareforremotedeletion)

## Constructors

### constructor

• **new ArchiveEngine**(`icloud`, `photosLibrary`)

Creates a new Archive Engine object

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `icloud` | [`iCloud`](../wiki/lib.icloud.icloud.iCloud) | The iCloud connection |
| `photosLibrary` | [`PhotosLibrary`](../wiki/lib.photos-library.photos-library.PhotosLibrary) | The local photos library |

#### Defined in

[lib/archive-engine/archive-engine.ts:31](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/archive-engine/archive-engine.ts#L31)

## Properties

### icloud

• **icloud**: [`iCloud`](../wiki/lib.icloud.icloud.iCloud)

The remote iCloud connection

#### Defined in

[lib/archive-engine/archive-engine.ts:24](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/archive-engine/archive-engine.ts#L24)

___

### photosLibrary

• **photosLibrary**: [`PhotosLibrary`](../wiki/lib.photos-library.photos-library.PhotosLibrary)

The local photos library

#### Defined in

[lib/archive-engine/archive-engine.ts:19](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/archive-engine/archive-engine.ts#L19)

## Methods

### archivePath

▸ **archivePath**(`archivePath`, `assetList`): `Promise`<`void`\>

This will archive an Album stored in the given location and delete it's remote representation, if remoteDelete is set

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `archivePath` | `string` | The path to the local album. The named path is expected. |
| `assetList` | [`Asset`](../wiki/lib.photos-library.model.asset.Asset)[] | The current remote asset list |

#### Returns

`Promise`<`void`\>

A Promise, that resolves once the path has been archived

**`Remarks`**

This function expects the asset to be located in the primary zone - shared assets in folders is currently not supported by the api

**`Throws`**

An iCPSError if the album could not be archived
 ARCHIVE_START - When the archiving starts
 PERSISTING_START - When the persisting starts
 REMOTE_DELETE - When the remote deletion starts
 ARCHIVE_DONE - When the archiving is done
 ARCHIVE_ASSET_ERROR - When an error occurs while persisting an asset

#### Defined in

[lib/archive-engine/archive-engine.ts:49](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/archive-engine/archive-engine.ts#L49)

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

A Promise that resolves, once the file has been copied or rejects, in case there was an error

#### Defined in

[lib/archive-engine/archive-engine.ts:117](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/archive-engine/archive-engine.ts#L117)

___

### prepareForRemoteDeletion

▸ **prepareForRemoteDeletion**(`assetPath`, `assetList`): `string`

Prepares the asset for deletion

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `assetPath` | `string` | The path to the assets location in the Assets folder |
| `assetList` | [`Asset`](../wiki/lib.photos-library.model.asset.Asset)[] | A full list of all remote assets |

#### Returns

`string`

A string containing the asset's recordName or undefined, if the asset should not be deleted

**`Throws`**

An iCPSError if loading fails

#### Defined in

[lib/archive-engine/archive-engine.ts:133](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/archive-engine/archive-engine.ts#L133)
