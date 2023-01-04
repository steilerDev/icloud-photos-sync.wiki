# Class: AssetID

[lib/icloud/icloud-photos/query-parser](../wiki/lib.icloud.icloud-photos.query-parser).AssetID

Represents a resources returned from the API, called 'asset id' as per API. Can be found as a record on a CPLAsset or CPLMaster

## Table of contents

### Constructors

- [constructor](../wiki/lib.icloud.icloud-photos.query-parser.AssetID#constructor)

### Properties

- [downloadURL](../wiki/lib.icloud.icloud-photos.query-parser.AssetID#downloadurl)
- [fileChecksum](../wiki/lib.icloud.icloud-photos.query-parser.AssetID#filechecksum)
- [referenceChecksum](../wiki/lib.icloud.icloud-photos.query-parser.AssetID#referencechecksum)
- [size](../wiki/lib.icloud.icloud-photos.query-parser.AssetID#size)
- [wrappingKey](../wiki/lib.icloud.icloud-photos.query-parser.AssetID#wrappingkey)

### Methods

- [parseFromQuery](../wiki/lib.icloud.icloud-photos.query-parser.AssetID#parsefromquery)

## Constructors

### constructor

• **new AssetID**()

## Properties

### downloadURL

• **downloadURL**: `string`

The backend URL for this asset

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:35](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/icloud-photos/query-parser.ts#L35)

___

### fileChecksum

• **fileChecksum**: `string`

Checksum of the file:
28 chars, probably base64 encoded (21 bytes / 168 bit)
Unsure how this is computed

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:18](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/icloud-photos/query-parser.ts#L18)

___

### referenceChecksum

• **referenceChecksum**: `string`

An unknown checksum, different form fileChecksum.
Probably base64 encoded

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:31](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/icloud-photos/query-parser.ts#L31)

___

### size

• **size**: `number`

File size in bytes

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:22](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/icloud-photos/query-parser.ts#L22)

___

### wrappingKey

• **wrappingKey**: `string`

Probably base64 encoded

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:26](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/icloud-photos/query-parser.ts#L26)

## Methods

### parseFromQuery

▸ `Static` **parseFromQuery**(`assetId`): [`AssetID`](../wiki/lib.icloud.icloud-photos.query-parser.AssetID)

Parses from a record sourced through the API

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `assetId` | `unknown` | The plain JSON object, as returned by the API |

#### Returns

[`AssetID`](../wiki/lib.icloud.icloud-photos.query-parser.AssetID)

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:41](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/icloud-photos/query-parser.ts#L41)
