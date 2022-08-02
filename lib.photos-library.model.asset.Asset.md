# Class: Asset

[lib/photos-library/model/asset](../wiki/lib.photos-library.model.asset).Asset

This class represents an Asset in the Photo Library

## Implements

- [`PEntity`](../wiki/lib.photos-library.model.photos-entity.PEntity)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\>

## Table of contents

### Constructors

- [constructor](../wiki/lib.photos-library.model.asset.Asset#constructor)

### Properties

- [downloadURL](../wiki/lib.photos-library.model.asset.Asset#downloadurl)
- [fileChecksum](../wiki/lib.photos-library.model.asset.Asset#filechecksum)
- [fileType](../wiki/lib.photos-library.model.asset.Asset#filetype)
- [modified](../wiki/lib.photos-library.model.asset.Asset#modified)
- [referenceChecksum](../wiki/lib.photos-library.model.asset.Asset#referencechecksum)
- [size](../wiki/lib.photos-library.model.asset.Asset#size)
- [wrappingKey](../wiki/lib.photos-library.model.asset.Asset#wrappingkey)

### Methods

- [equal](../wiki/lib.photos-library.model.asset.Asset#equal)
- [getAssetFilePath](../wiki/lib.photos-library.model.asset.Asset#getassetfilepath)
- [getAssetFilename](../wiki/lib.photos-library.model.asset.Asset#getassetfilename)
- [getDisplayName](../wiki/lib.photos-library.model.asset.Asset#getdisplayname)
- [getUUID](../wiki/lib.photos-library.model.asset.Asset#getuuid)
- [unpack](../wiki/lib.photos-library.model.asset.Asset#unpack)
- [verify](../wiki/lib.photos-library.model.asset.Asset#verify)
- [verifyChecksum](../wiki/lib.photos-library.model.asset.Asset#verifychecksum)
- [verifySize](../wiki/lib.photos-library.model.asset.Asset#verifysize)
- [fromCPL](../wiki/lib.photos-library.model.asset.Asset#fromcpl)
- [fromFile](../wiki/lib.photos-library.model.asset.Asset#fromfile)

## Constructors

### constructor

• `Private` **new Asset**(`fileChecksum`, `size`, `fileType`, `modified`, `wrappingKey?`, `referenceChecksum?`, `downloadURL?`)

Creates a new Asset object

#### Parameters

| Name | Type |
| :------ | :------ |
| `fileChecksum` | `string` |
| `size` | `number` |
| `fileType` | [`FileType`](../wiki/lib.photos-library.model.file-type.FileType) |
| `modified` | `number` |
| `wrappingKey?` | `string` |
| `referenceChecksum?` | `string` |
| `downloadURL?` | `string` |

#### Defined in

[lib/photos-library/model/asset.ts:50](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L50)

## Properties

### downloadURL

• `Optional` **downloadURL**: `string`

The download URL of this asset (only present if fetched from CPL)

#### Defined in

[lib/photos-library/model/asset.ts:38](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L38)

___

### fileChecksum

• **fileChecksum**: `string`

Checksum of the asset

#### Defined in

[lib/photos-library/model/asset.ts:14](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L14)

___

### fileType

• **fileType**: [`FileType`](../wiki/lib.photos-library.model.file-type.FileType)

The file type of this asset

#### Defined in

[lib/photos-library/model/asset.ts:26](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L26)

___

### modified

• **modified**: `number`

Modified timestamp as epoch timestamp

#### Defined in

[lib/photos-library/model/asset.ts:22](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L22)

___

### referenceChecksum

• `Optional` **referenceChecksum**: `string`

The reference checksum of this asset (unknown usage, taken from backend, only present if fetched from CPL)

#### Defined in

[lib/photos-library/model/asset.ts:34](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L34)

___

### size

• **size**: `number`

Filesize in bytes of this asset

#### Defined in

[lib/photos-library/model/asset.ts:18](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L18)

___

### wrappingKey

• `Optional` **wrappingKey**: `string`

The wrapping key of this asset (unknown usage, taken from backend, only present if fetched from CPL)

#### Defined in

[lib/photos-library/model/asset.ts:30](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L30)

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

[lib/photos-library/model/asset.ts:99](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L99)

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

[lib/photos-library/model/asset.ts:112](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L112)

___

### getAssetFilename

▸ **getAssetFilename**(): `string`

#### Returns

`string`

A filename safe-encoded UUID of this instance with the correct file extension

#### Defined in

[lib/photos-library/model/asset.ts:123](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L123)

___

### getDisplayName

▸ **getDisplayName**(): `string`

#### Returns

`string`

A display name for this instance

#### Implementation of

[PEntity](../wiki/lib.photos-library.model.photos-entity.PEntity).[getDisplayName](../wiki/lib.photos-library.model.photos-entity.PEntity#getdisplayname)

#### Defined in

[lib/photos-library/model/asset.ts:240](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L240)

___

### getUUID

▸ **getUUID**(): `string`

#### Returns

`string`

The UUID of this instance

#### Implementation of

[PEntity](../wiki/lib.photos-library.model.photos-entity.PEntity).[getUUID](../wiki/lib.photos-library.model.photos-entity.PEntity#getuuid)

#### Defined in

[lib/photos-library/model/asset.ts:134](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L134)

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

[lib/photos-library/model/asset.ts:248](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L248)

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

[lib/photos-library/model/asset.ts:143](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L143)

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

[lib/photos-library/model/asset.ts:162](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L162)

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

[lib/photos-library/model/asset.ts:152](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L152)

___

### fromCPL

▸ `Static` **fromCPL**(`asset`, `assetType`, `modified`): [`Asset`](../wiki/lib.photos-library.model.asset.Asset)

Creates an Asset from the information provided by the backend

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `asset` | [`AssetID`](../wiki/lib.icloud.icloud-photos.query-parser.AssetID) | The AssetID object returned from the backend |
| `assetType` | `string` | The assetType string, describing the filetype |
| `modified` | `number` | The modified date as returned from the backend (converted to epoch time in this function, as it is returned in milliseconds) |

#### Returns

[`Asset`](../wiki/lib.photos-library.model.asset.Asset)

An Asset based on the backend objects

#### Defined in

[lib/photos-library/model/asset.ts:67](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L67)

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

[lib/photos-library/model/asset.ts:85](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/asset.ts#L85)
