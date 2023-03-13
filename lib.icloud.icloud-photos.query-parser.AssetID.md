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

[src/lib/icloud/icloud-photos/query-parser.ts:36](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/query-parser.ts#L36)

___

### fileChecksum

• **fileChecksum**: `string`

Checksum of the file:
28 chars, probably base64 encoded (21 bytes / 168 bit)
Unsure how this is computed

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:19](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/query-parser.ts#L19)

___

### referenceChecksum

• **referenceChecksum**: `string`

An unknown checksum, different form fileChecksum.
Probably base64 encoded

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:32](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/query-parser.ts#L32)

___

### size

• **size**: `number`

File size in bytes

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:23](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/query-parser.ts#L23)

___

### wrappingKey

• **wrappingKey**: `string`

Probably base64 encoded

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:27](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/query-parser.ts#L27)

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

[src/lib/icloud/icloud-photos/query-parser.ts:42](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/query-parser.ts#L42)
