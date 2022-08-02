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

[lib/icloud/icloud-photos/query-parser.ts:34](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-parser.ts#L34)

___

### fileChecksum

• **fileChecksum**: `string`

Checksum of the file:
28 chars, probably base64 encoded (21 bytes / 168 bit)
Unsure how this is computed

#### Defined in

[lib/icloud/icloud-photos/query-parser.ts:17](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-parser.ts#L17)

___

### referenceChecksum

• **referenceChecksum**: `string`

An unknown checksum, different form fileChecksum.
Probably base64 encoded

#### Defined in

[lib/icloud/icloud-photos/query-parser.ts:30](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-parser.ts#L30)

___

### size

• **size**: `number`

Filesize in bytes

#### Defined in

[lib/icloud/icloud-photos/query-parser.ts:21](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-parser.ts#L21)

___

### wrappingKey

• **wrappingKey**: `string`

Probably base64 encoded

#### Defined in

[lib/icloud/icloud-photos/query-parser.ts:25](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-parser.ts#L25)

## Methods

### parseFromQuery

▸ `Static` **parseFromQuery**(`assetId`): [`AssetID`](../wiki/lib.icloud.icloud-photos.query-parser.AssetID)

#### Parameters

| Name | Type |
| :------ | :------ |
| `assetId` | `any` |

#### Returns

[`AssetID`](../wiki/lib.icloud.icloud-photos.query-parser.AssetID)

#### Defined in

[lib/icloud/icloud-photos/query-parser.ts:36](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-parser.ts#L36)
