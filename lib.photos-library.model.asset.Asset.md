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
- [zone](../wiki/lib.photos-library.model.asset.Asset#zone)

### Methods

- [apply](../wiki/lib.photos-library.model.asset.Asset#apply)
- [equal](../wiki/lib.photos-library.model.asset.Asset#equal)
- [getAssetFilePath](../wiki/lib.photos-library.model.asset.Asset#getassetfilepath)
- [getAssetFilename](../wiki/lib.photos-library.model.asset.Asset#getassetfilename)
- [getDisplayName](../wiki/lib.photos-library.model.asset.Asset#getdisplayname)
- [getPrettyFilename](../wiki/lib.photos-library.model.asset.Asset#getprettyfilename)
- [getUUID](../wiki/lib.photos-library.model.asset.Asset#getuuid)
- [verify](../wiki/lib.photos-library.model.asset.Asset#verify)
- [withinRange](../wiki/lib.photos-library.model.asset.Asset#withinrange)
- [fromCPL](../wiki/lib.photos-library.model.asset.Asset#fromcpl)
- [fromFile](../wiki/lib.photos-library.model.asset.Asset#fromfile)

## Constructors

### constructor

• **new Asset**(`fileChecksum`, `size`, `fileType`, `modified`, `zone`, `assetType?`, `origFilename?`, `wrappingKey?`, `referenceChecksum?`, `downloadURL?`, `recordName?`, `isFavorite?`)

Creates a new Asset object

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `fileChecksum` | `string` |  |
| `size` | `number` |  |
| `fileType` | [`FileType`](../wiki/lib.photos-library.model.file-type.FileType) |  |
| `modified` | `number` |  |
| `zone` | [`Zones`](../wiki/lib.icloud.icloud-photos.query-builder.Zones) | Which zone is this asset belonging to |
| `assetType?` | [`AssetType`](../wiki/lib.photos-library.model.asset.AssetType) | If this asset is the original or an edit |
| `origFilename?` | `string` | The original filename, extracted from the parent object |
| `wrappingKey?` | `string` |  |
| `referenceChecksum?` | `string` |  |
| `downloadURL?` | `string` |  |
| `recordName?` | `string` | - |
| `isFavorite?` | `boolean` | - |

#### Defined in

[src/lib/photos-library/model/asset.ts:97](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/asset.ts#L97)

## Properties

### assetType

• **assetType**: [`AssetType`](../wiki/lib.photos-library.model.asset.AssetType)

Shows which version of the asset this is

#### Defined in

[src/lib/photos-library/model/asset.ts:52](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/asset.ts#L52)

___

### downloadURL

• `Optional` **downloadURL**: `string`

The download URL of this asset (only present if fetched from CPL)

#### Defined in

[src/lib/photos-library/model/asset.ts:74](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/asset.ts#L74)

___

### fileChecksum

• **fileChecksum**: `string`

Checksum of the asset

#### Defined in

[src/lib/photos-library/model/asset.ts:36](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/asset.ts#L36)

___

### fileType

• **fileType**: [`FileType`](../wiki/lib.photos-library.model.file-type.FileType)

The file type of this asset

#### Defined in

[src/lib/photos-library/model/asset.ts:48](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/asset.ts#L48)

___

### isFavorite

• `Optional` **isFavorite**: `boolean`

Flag, if this asset is favorite

#### Defined in

[src/lib/photos-library/model/asset.ts:82](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/asset.ts#L82)

___

### modified

• **modified**: `number`

Modified timestamp as epoch timestamp (ms since epoch)

#### Defined in

[src/lib/photos-library/model/asset.ts:44](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/asset.ts#L44)

___

### origFilename

• **origFilename**: `string`

The original filename of this asset

#### Defined in

[src/lib/photos-library/model/asset.ts:56](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/asset.ts#L56)

___

### recordName

• `Optional` **recordName**: `string`

Record name of the associated CPL Asset

#### Defined in

[src/lib/photos-library/model/asset.ts:78](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/asset.ts#L78)

___

### referenceChecksum

• `Optional` **referenceChecksum**: `string`

The reference checksum of this asset (unknown usage, taken from backend, only present if fetched from CPL)

#### Defined in

[src/lib/photos-library/model/asset.ts:70](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/asset.ts#L70)

___

### size

• **size**: `number`

File size in bytes of this asset

#### Defined in

[src/lib/photos-library/model/asset.ts:40](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/asset.ts#L40)

___

### wrappingKey

• `Optional` **wrappingKey**: `string`

The wrapping key of this asset (unknown usage, taken from backend, only present if fetched from CPL)

#### Defined in

[src/lib/photos-library/model/asset.ts:66](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/asset.ts#L66)

___

### zone

• **zone**: [`Zones`](../wiki/lib.icloud.icloud-photos.query-builder.Zones)

The zone this file is belonging to

#### Defined in

[src/lib/photos-library/model/asset.ts:61](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/asset.ts#L61)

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

[src/lib/photos-library/model/asset.ts:175](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/asset.ts#L175)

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

[src/lib/photos-library/model/asset.ts:162](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/asset.ts#L162)

___

### getAssetFilePath

▸ **getAssetFilePath**(`dir`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `dir` | `string` |

#### Returns

`string`

The full asset file path under the provided directory

#### Defined in

[src/lib/photos-library/model/asset.ts:184](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/asset.ts#L184)

___

### getAssetFilename

▸ **getAssetFilename**(): `string`

#### Returns

`string`

A filename safe-encoded UUID of this instance with the correct file extension

#### Defined in

[src/lib/photos-library/model/asset.ts:195](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/asset.ts#L195)

___

### getDisplayName

▸ **getDisplayName**(): `string`

#### Returns

`string`

A display name for this instance

#### Implementation of

[PEntity](../wiki/lib.photos-library.model.photos-entity.PEntity).[getDisplayName](../wiki/lib.photos-library.model.photos-entity.PEntity#getdisplayname)

#### Defined in

[src/lib/photos-library/model/asset.ts:347](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/asset.ts#L347)

___

### getPrettyFilename

▸ **getPrettyFilename**(): `string`

#### Returns

`string`

The human readable / pretty printed filename of this asset, based on the filename of the original file imported.

#### Defined in

[src/lib/photos-library/model/asset.ts:206](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/asset.ts#L206)

___

### getUUID

▸ **getUUID**(): `string`

#### Returns

`string`

The UUID of this instance

#### Implementation of

[PEntity](../wiki/lib.photos-library.model.photos-entity.PEntity).[getUUID](../wiki/lib.photos-library.model.photos-entity.PEntity#getuuid)

#### Defined in

[src/lib/photos-library/model/asset.ts:217](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/asset.ts#L217)

___

### verify

▸ **verify**(`filePath`): `Promise`<`boolean`\>

Verifies that the object representation matches the given file

**`Throws`**

An error, if verification fails

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `filePath` | `string` | The path, where the file is expected |

#### Returns

`Promise`<`boolean`\>

True if the provided file matches this object representation

#### Defined in

[src/lib/photos-library/model/asset.ts:227](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/asset.ts#L227)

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

[src/lib/photos-library/model/asset.ts:258](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/asset.ts#L258)

___

### fromCPL

▸ `Static` **fromCPL**(`asset`, `fileTypeDescriptor`, `fileTypeExt`, `modified`, `origFilename`, `assetType`, `recordName`, `isFavorite`, `zone`): [`Asset`](../wiki/lib.photos-library.model.asset.Asset)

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
| `isFavorite` | `number` | - |
| `zone` | `string` | Specifies the zone this asset is belonging to |

#### Returns

[`Asset`](../wiki/lib.photos-library.model.asset.Asset)

An Asset based on the backend objects

#### Defined in

[src/lib/photos-library/model/asset.ts:123](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/asset.ts#L123)

___

### fromFile

▸ `Static` **fromFile**(`fileName`, `stats`, `zone`): [`Asset`](../wiki/lib.photos-library.model.asset.Asset)

Creates an Asset from a given file

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `fileName` | `string` | The file name of the file |
| `stats` | `Stats` | The metadata associated with the file |
| `zone` | [`Zones`](../wiki/lib.icloud.icloud-photos.query-builder.Zones) | Specifies the zone this asset is belonging to |

#### Returns

[`Asset`](../wiki/lib.photos-library.model.asset.Asset)

An Asset based on the file information

#### Defined in

[src/lib/photos-library/model/asset.ts:147](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/asset.ts#L147)
