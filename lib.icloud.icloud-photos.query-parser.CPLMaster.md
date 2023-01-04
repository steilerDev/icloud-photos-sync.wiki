# Class: CPLMaster

[lib/icloud/icloud-photos/query-parser](../wiki/lib.icloud.icloud-photos.query-parser).CPLMaster

CPLMaster is the original file associated to a CPLAsset. This contains the original filename of the file and an unmodified version of the BLOB

## Table of contents

### Constructors

- [constructor](../wiki/lib.icloud.icloud-photos.query-parser.CPLMaster#constructor)

### Properties

- [filenameEnc](../wiki/lib.icloud.icloud-photos.query-parser.CPLMaster#filenameenc)
- [modified](../wiki/lib.icloud.icloud-photos.query-parser.CPLMaster#modified)
- [recordName](../wiki/lib.icloud.icloud-photos.query-parser.CPLMaster#recordname)
- [resource](../wiki/lib.icloud.icloud-photos.query-parser.CPLMaster#resource)
- [resourceType](../wiki/lib.icloud.icloud-photos.query-parser.CPLMaster#resourcetype)

### Methods

- [parseFromQuery](../wiki/lib.icloud.icloud-photos.query-parser.CPLMaster#parsefromquery)

## Constructors

### constructor

• **new CPLMaster**()

## Properties

### filenameEnc

• **filenameEnc**: `String`

Base64 encoded filename

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:223](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/query-parser.ts#L223)

___

### modified

• **modified**: `number`

Timestamp in nanoseconds since epoch

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:227](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/query-parser.ts#L227)

___

### recordName

• **recordName**: `string`

(Unique?) hash of the file

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:211](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/query-parser.ts#L211)

___

### resource

• **resource**: [`AssetID`](../wiki/lib.icloud.icloud-photos.query-parser.AssetID)

The master asset attached to this record

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:215](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/query-parser.ts#L215)

___

### resourceType

• **resourceType**: `string`

The type of asset attached to this record

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:219](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/query-parser.ts#L219)

## Methods

### parseFromQuery

▸ `Static` **parseFromQuery**(`cplRecord`): [`CPLMaster`](../wiki/lib.icloud.icloud-photos.query-parser.CPLMaster)

Parses from a record sourced through the API

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cplRecord` | `unknown` | The plain JSON object, as returned by the API |

#### Returns

[`CPLMaster`](../wiki/lib.icloud.icloud-photos.query-parser.CPLMaster)

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:244](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/query-parser.ts#L244)
