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
- [isFavorite](../wiki/lib.photos-library.model.asset.Asset#isfavorite)
- [modified](../wiki/lib.photos-library.model.asset.Asset#modified)
- [origFilename](../wiki/lib.photos-library.model.asset.Asset#origfilename)
- [recordName](../wiki/lib.photos-library.model.asset.Asset#recordname)
- [referenceChecksum](../wiki/lib.photos-library.model.asset.Asset#referencechecksum)
- [size](../wiki/lib.photos-library.model.asset.Asset#size)
- [wrappingKey](../wiki/lib.photos-library.model.asset.Asset#wrappingkey)

### Methods

- [apply](../wiki/lib.photos-library.model.asset.Asset#apply)
- [equal](../wiki/lib.photos-library.model.asset.Asset#equal)
- [getAssetFilePath](../wiki/lib.photos-library.model.asset.Asset#getassetfilepath)
- [getAssetFilename](../wiki/lib.photos-library.model.asset.Asset#getassetfilename)
- [getDisplayName](../wiki/lib.photos-library.model.asset.Asset#getdisplayname)
- [getPrettyFilename](../wiki/lib.photos-library.model.asset.Asset#getprettyfilename)
- [getUUID](../wiki/lib.photos-library.model.asset.Asset#getuuid)
- [verify](../wiki/lib.photos-library.model.asset.Asset#verify)
- [verifyChecksum](../wiki/lib.photos-library.model.asset.Asset#verifychecksum)
- [verifyMTime](../wiki/lib.photos-library.model.asset.Asset#verifymtime)
- [verifySize](../wiki/lib.photos-library.model.asset.Asset#verifysize)
- [withinRange](../wiki/lib.photos-library.model.asset.Asset#withinrange)
- [fromCPL](../wiki/lib.photos-library.model.asset.Asset#fromcpl)
- [fromFile](../wiki/lib.photos-library.model.asset.Asset#fromfile)

## Constructors

### constructor

• **new Asset**(`fileChecksum`, `size`, `fileType`, `modified`, `assetType?`, `origFilename?`, `wrappingKey?`, `referenceChecksum?`, `downloadURL?`, `recordName?`, `isFavorite?`)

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
| `recordName?` | `string` | - |
| `isFavorite?` | `boolean` | - |

#### Defined in

[src/lib/photos-library/model/asset.ts:85](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L85)

## Properties

### assetType

• **assetType**: [`AssetType`](../wiki/lib.photos-library.model.asset.AssetType)

Shows which version of the asset this is

#### Defined in

[src/lib/photos-library/model/asset.ts:47](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L47)

___

### downloadURL

• `Optional` **downloadURL**: `string`

The download URL of this asset (only present if fetched from CPL)

#### Defined in

[src/lib/photos-library/model/asset.ts:63](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L63)

___

### fileChecksum

• **fileChecksum**: `string`

Checksum of the asset

#### Defined in

[src/lib/photos-library/model/asset.ts:31](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L31)

___

### fileType

• **fileType**: [`FileType`](../wiki/lib.photos-library.model.file-type.FileType)

The file type of this asset

#### Defined in

[src/lib/photos-library/model/asset.ts:43](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L43)

___

### isFavorite

• `Optional` **isFavorite**: `boolean`

Flag, if this asset is favorite

#### Defined in

[src/lib/photos-library/model/asset.ts:71](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L71)

___

### modified

• **modified**: `number`

Modified timestamp as epoch timestamp (ms since epoch)

#### Defined in

[src/lib/photos-library/model/asset.ts:39](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L39)

___

### origFilename

• **origFilename**: `string`

The original filename of this asset

#### Defined in

[src/lib/photos-library/model/asset.ts:51](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L51)

___

### recordName

• `Optional` **recordName**: `string`

Record name of the associated CPL Asset

#### Defined in

[src/lib/photos-library/model/asset.ts:67](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L67)

___

### referenceChecksum

• `Optional` **referenceChecksum**: `string`

The reference checksum of this asset (unknown usage, taken from backend, only present if fetched from CPL)

#### Defined in

[src/lib/photos-library/model/asset.ts:59](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L59)

___

### size

• **size**: `number`

File size in bytes of this asset

#### Defined in

[src/lib/photos-library/model/asset.ts:35](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L35)

___

### wrappingKey

• `Optional` **wrappingKey**: `string`

The wrapping key of this asset (unknown usage, taken from backend, only present if fetched from CPL)

#### Defined in

[src/lib/photos-library/model/asset.ts:55](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L55)

## Methods

### apply

▸ **apply**(`_localEntity`): [`Asset`](../wiki/lib.photos-library.model.asset.Asset)

Should only be called on a 'remote' entity. Will apply the local entity's properties to the remote one

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `_localEntity` | [`Asset`](../wiki/lib.photos-library.model.asset.Asset) | The local entity |

#### Returns

[`Asset`](../wiki/lib.photos-library.model.asset.Asset)

This object with the applied properties

#### Implementation of

[PEntity](../wiki/lib.photos-library.model.photos-entity.PEntity).[apply](../wiki/lib.photos-library.model.photos-entity.PEntity#apply)

#### Defined in

[src/lib/photos-library/model/asset.ts:158](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L158)

___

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

[src/lib/photos-library/model/asset.ts:145](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L145)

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

[src/lib/photos-library/model/asset.ts:167](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L167)

___

### getAssetFilename

▸ **getAssetFilename**(): `string`

#### Returns

`string`

A filename safe-encoded UUID of this instance with the correct file extension

#### Defined in

[src/lib/photos-library/model/asset.ts:178](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L178)

___

### getDisplayName

▸ **getDisplayName**(): `string`

#### Returns

`string`

A display name for this instance

#### Implementation of

[PEntity](../wiki/lib.photos-library.model.photos-entity.PEntity).[getDisplayName](../wiki/lib.photos-library.model.photos-entity.PEntity#getdisplayname)

#### Defined in

[src/lib/photos-library/model/asset.ts:329](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L329)

___

### getPrettyFilename

▸ **getPrettyFilename**(): `string`

#### Returns

`string`

The human readable / pretty printed filename of this asset, based on the filename of the original file imported.

#### Defined in

[src/lib/photos-library/model/asset.ts:189](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L189)

___

### getUUID

▸ **getUUID**(): `string`

#### Returns

`string`

The UUID of this instance

#### Implementation of

[PEntity](../wiki/lib.photos-library.model.photos-entity.PEntity).[getUUID](../wiki/lib.photos-library.model.photos-entity.PEntity#getuuid)

#### Defined in

[src/lib/photos-library/model/asset.ts:200](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L200)

___

### verify

▸ **verify**(`file`, `fileStats`): `boolean`

Verifies that the object representation matches the given file

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `file` | `Buffer` | The read file |
| `fileStats` | `Stats` | The file stats object to investigate the metadata |

#### Returns

`boolean`

True if the provided file matches this object representation

#### Defined in

[src/lib/photos-library/model/asset.ts:210](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L210)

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

[src/lib/photos-library/model/asset.ts:251](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L251)

___

### verifyMTime

▸ `Private` **verifyMTime**(`fileStats`): `boolean`

Verifies that the modified timestamps matches the one of the given file
(due to potential rounding errors, we are checking if the timestamp is within 10ms)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `fileStats` | `Stats` | The file stats object to investigate the metadata |

#### Returns

`boolean`

True if the modified time matches

#### Defined in

[src/lib/photos-library/model/asset.ts:220](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L220)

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

[src/lib/photos-library/model/asset.ts:241](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L241)

___

### withinRange

▸ `Private` **withinRange**(`x`, `y`, `range`): `boolean`

Checks if one number is within the range of another number

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | One number |
| `y` | `number` | Other number |
| `range` | `number` | Range to check |

#### Returns

`boolean`

true if within range, false otherwise

#### Defined in

[src/lib/photos-library/model/asset.ts:231](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L231)

___

### fromCPL

▸ `Static` **fromCPL**(`asset`, `fileTypeDescriptor`, `fileTypeExt`, `modified`, `origFilename`, `assetType`, `recordName`, `isFavorite`): [`Asset`](../wiki/lib.photos-library.model.asset.Asset)

Creates an Asset from the information provided by the backend

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `asset` | [`AssetID`](../wiki/lib.icloud.icloud-photos.query-parser.AssetID) | The AssetID object returned from the backend |
| `fileTypeDescriptor` | `string` | The assetType string, describing the filetype |
| `fileTypeExt` | `string` | The assetTypes's extension as derived from the encoded filename |
| `modified` | `number` | The modified date as returned from the backend (in ms since epoch) |
| `origFilename` | `string` | The original filename, extracted from the parent object |
| `assetType` | [`AssetType`](../wiki/lib.photos-library.model.asset.AssetType) | If this asset is the original or an edit |
| `recordName` | `string` | - |
| `isFavorite` | `boolean` | - |

#### Returns

[`Asset`](../wiki/lib.photos-library.model.asset.Asset)

An Asset based on the backend objects

#### Defined in

[src/lib/photos-library/model/asset.ts:109](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L109)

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

[src/lib/photos-library/model/asset.ts:131](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/photos-library/model/asset.ts#L131)
