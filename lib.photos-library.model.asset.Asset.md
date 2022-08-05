# Class: Asset

[lib/photos-library/model/asset](../wiki/lib.photos-library.model.asset).Asset

This class represents an Asset in the Photo Library

## Implements

- [`PEntity`](../wiki/lib.photos-library.model.photos-entity.PEntity)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\>

## Table of contents

### Constructors

- [constructor](../wiki/lib.photos-library.model.asset.Asset#constructor)

### Properties

- [assetType](../wiki/lib.photos-library.model.asset.Asset#assettype)
- [downloadURL](../wiki/lib.photos-library.model.asset.Asset#downloadurl)
- [fileChecksum](../wiki/lib.photos-library.model.asset.Asset#filechecksum)
- [fileType](../wiki/lib.photos-library.model.asset.Asset#filetype)
- [modified](../wiki/lib.photos-library.model.asset.Asset#modified)
- [origFilename](../wiki/lib.photos-library.model.asset.Asset#origfilename)
- [referenceChecksum](../wiki/lib.photos-library.model.asset.Asset#referencechecksum)
- [size](../wiki/lib.photos-library.model.asset.Asset#size)
- [wrappingKey](../wiki/lib.photos-library.model.asset.Asset#wrappingkey)

### Methods

- [equal](../wiki/lib.photos-library.model.asset.Asset#equal)
- [getAssetFilePath](../wiki/lib.photos-library.model.asset.Asset#getassetfilepath)
- [getAssetFilename](../wiki/lib.photos-library.model.asset.Asset#getassetfilename)
- [getDisplayName](../wiki/lib.photos-library.model.asset.Asset#getdisplayname)
- [getPrettyFilename](../wiki/lib.photos-library.model.asset.Asset#getprettyfilename)
- [getUUID](../wiki/lib.photos-library.model.asset.Asset#getuuid)
- [unpack](../wiki/lib.photos-library.model.asset.Asset#unpack)
- [verify](../wiki/lib.photos-library.model.asset.Asset#verify)
- [verifyChecksum](../wiki/lib.photos-library.model.asset.Asset#verifychecksum)
- [verifySize](../wiki/lib.photos-library.model.asset.Asset#verifysize)
- [fromCPL](../wiki/lib.photos-library.model.asset.Asset#fromcpl)
- [fromFile](../wiki/lib.photos-library.model.asset.Asset#fromfile)

## Constructors

### constructor

• `Private` **new Asset**(`fileChecksum`, `size`, `fileType`, `modified`, `assetType?`, `origFilename?`, `wrappingKey?`, `referenceChecksum?`, `downloadURL?`)

Creates a new Asset object

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `fileChecksum` | `string` |  |
| `size` | `number` |  |
| `fileType` | [`FileType`](../wiki/lib.photos-library.model.file-type.FileType) |  |
| `modified` | `number` |  |
| `assetType?` | [`AssetType`](../wiki/lib.photos-library.model.asset.AssetType) | If this asset is the original or an edit |
| `origFilename?` | `string` | The original filename, extracted from the parent object |
| `wrappingKey?` | `string` |  |
| `referenceChecksum?` | `string` |  |
| `downloadURL?` | `string` |  |

#### Defined in

[lib/photos-library/model/asset.ts:73](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L73)

## Properties

### assetType

• **assetType**: [`AssetType`](../wiki/lib.photos-library.model.asset.AssetType)

Shows which version of the asset this is

#### Defined in

[lib/photos-library/model/asset.ts:43](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L43)

___

### downloadURL

• `Optional` **downloadURL**: `string`

The download URL of this asset (only present if fetched from CPL)

#### Defined in

[lib/photos-library/model/asset.ts:59](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L59)

___

### fileChecksum

• **fileChecksum**: `string`

Checksum of the asset

#### Defined in

[lib/photos-library/model/asset.ts:27](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L27)

___

### fileType

• **fileType**: [`FileType`](../wiki/lib.photos-library.model.file-type.FileType)

The file type of this asset

#### Defined in

[lib/photos-library/model/asset.ts:39](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L39)

___

### modified

• **modified**: `number`

Modified timestamp as epoch timestamp

#### Defined in

[lib/photos-library/model/asset.ts:35](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L35)

___

### origFilename

• **origFilename**: `string`

The original filename of this asset

#### Defined in

[lib/photos-library/model/asset.ts:47](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L47)

___

### referenceChecksum

• `Optional` **referenceChecksum**: `string`

The reference checksum of this asset (unknown usage, taken from backend, only present if fetched from CPL)

#### Defined in

[lib/photos-library/model/asset.ts:55](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L55)

___

### size

• **size**: `number`

Filesize in bytes of this asset

#### Defined in

[lib/photos-library/model/asset.ts:31](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L31)

___

### wrappingKey

• `Optional` **wrappingKey**: `string`

The wrapping key of this asset (unknown usage, taken from backend, only present if fetched from CPL)

#### Defined in

[lib/photos-library/model/asset.ts:51](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L51)

## Methods

### equal

▸ **equal**(`asset`): `boolean`

Compares the provided asset to this asset instance

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `asset` | [`Asset`](../wiki/lib.photos-library.model.asset.Asset) | The asset to compare to |

#### Returns

`boolean`

True if provided asset matches this instance (based on fileChecksum, fileType, size and modified timestamp)

#### Implementation of

[PEntity](../wiki/lib.photos-library.model.photos-entity.PEntity).[equal](../wiki/lib.photos-library.model.photos-entity.PEntity#equal)

#### Defined in

[lib/photos-library/model/asset.ts:128](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L128)

___

### getAssetFilePath

▸ **getAssetFilePath**(`dir`): `string`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `dir` | `string` | The directory, where the file path should be based on |

#### Returns

`string`

The full asset file path under the provided directory

#### Defined in

[lib/photos-library/model/asset.ts:141](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L141)

___

### getAssetFilename

▸ **getAssetFilename**(): `string`

#### Returns

`string`

A filename safe-encoded UUID of this instance with the correct file extension

#### Defined in

[lib/photos-library/model/asset.ts:152](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L152)

___

### getDisplayName

▸ **getDisplayName**(): `string`

#### Returns

`string`

A display name for this instance

#### Implementation of

[PEntity](../wiki/lib.photos-library.model.photos-entity.PEntity).[getDisplayName](../wiki/lib.photos-library.model.photos-entity.PEntity#getdisplayname)

#### Defined in

[lib/photos-library/model/asset.ts:280](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L280)

___

### getPrettyFilename

▸ **getPrettyFilename**(): `string`

#### Returns

`string`

The human readable / pretty printed filename of this asset, based on the filename of the original file imported.

#### Defined in

[lib/photos-library/model/asset.ts:163](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L163)

___

### getUUID

▸ **getUUID**(): `string`

#### Returns

`string`

The UUID of this instance

#### Implementation of

[PEntity](../wiki/lib.photos-library.model.photos-entity.PEntity).[getUUID](../wiki/lib.photos-library.model.photos-entity.PEntity#getuuid)

#### Defined in

[lib/photos-library/model/asset.ts:174](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L174)

___

### unpack

▸ **unpack**(): [`Asset`](../wiki/lib.photos-library.model.asset.Asset)

Function to extract a plain Asset from the PEntity interface

#### Returns

[`Asset`](../wiki/lib.photos-library.model.asset.Asset)

- The plain Asset object

#### Implementation of

[PEntity](../wiki/lib.photos-library.model.photos-entity.PEntity).[unpack](../wiki/lib.photos-library.model.photos-entity.PEntity#unpack)

#### Defined in

[lib/photos-library/model/asset.ts:288](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L288)

___

### verify

▸ **verify**(`file`): `boolean`

Verifies that the object representation matches the given file

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `file` | `Buffer` | The read file |

#### Returns

`boolean`

True if the provided file matches this object representation

#### Defined in

[lib/photos-library/model/asset.ts:183](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L183)

___

### verifyChecksum

▸ `Private` **verifyChecksum**(`file`): `boolean`

Verifies the checksum of this file against the checksum stored in this object
This is currently NOT implemented, as the checksum algorithm is unknown.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `file` | `Buffer` | The read file |

#### Returns

`boolean`

True if checksum matches

#### Defined in

[lib/photos-library/model/asset.ts:202](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L202)

___

### verifySize

▸ `Private` **verifySize**(`file`): `boolean`

Compares the size of the file on disk with the size in this object

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `file` | `Buffer` | The read file |

#### Returns

`boolean`

True if the size matches

#### Defined in

[lib/photos-library/model/asset.ts:192](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L192)

___

### fromCPL

▸ `Static` **fromCPL**(`asset`, `fileTypeDescriptor`, `modified`, `origFilename`, `assetType`): [`Asset`](../wiki/lib.photos-library.model.asset.Asset)

Creates an Asset from the information provided by the backend

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `asset` | [`AssetID`](../wiki/lib.icloud.icloud-photos.query-parser.AssetID) | The AssetID object returned from the backend |
| `fileTypeDescriptor` | `string` | - |
| `modified` | `number` | The modified date as returned from the backend (converted to epoch time in this function, as it is returned in milliseconds) |
| `origFilename` | `string` | The original filename, extracted from the parent object |
| `assetType` | [`AssetType`](../wiki/lib.photos-library.model.asset.AssetType) | The assetType string, describing the filetype |

#### Returns

[`Asset`](../wiki/lib.photos-library.model.asset.Asset)

An Asset based on the backend objects

#### Defined in

[lib/photos-library/model/asset.ts:94](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L94)

___

### fromFile

▸ `Static` **fromFile**(`fileName`, `stats`): [`Asset`](../wiki/lib.photos-library.model.asset.Asset)

Creates an Asset from a given file

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `fileName` | `string` | The file name of the file |
| `stats` | `Stats` | The metadata associated with the file |

#### Returns

[`Asset`](../wiki/lib.photos-library.model.asset.Asset)

An Asset based on the file information

#### Defined in

[lib/photos-library/model/asset.ts:114](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L114)
