# Class: CPLAsset

[lib/icloud/icloud-photos/query-parser](../wiki/lib.icloud.icloud-photos.query-parser).CPLAsset

CPLAsset is a single asset shown in Photos.app. This asset is linked to a Master and might include a current resource

## Table of contents

### Constructors

- [constructor](../wiki/lib.icloud.icloud-photos.query-parser.CPLAsset#constructor)

### Properties

- [adjustmentType](../wiki/lib.icloud.icloud-photos.query-parser.CPLAsset#adjustmenttype)
- [favorite](../wiki/lib.icloud.icloud-photos.query-parser.CPLAsset#favorite)
- [masterRef](../wiki/lib.icloud.icloud-photos.query-parser.CPLAsset#masterref)
- [modified](../wiki/lib.icloud.icloud-photos.query-parser.CPLAsset#modified)
- [recordName](../wiki/lib.icloud.icloud-photos.query-parser.CPLAsset#recordname)
- [resource](../wiki/lib.icloud.icloud-photos.query-parser.CPLAsset#resource)
- [resourceType](../wiki/lib.icloud.icloud-photos.query-parser.CPLAsset#resourcetype)
- [zoneName](../wiki/lib.icloud.icloud-photos.query-parser.CPLAsset#zonename)

### Methods

- [parseFromQuery](../wiki/lib.icloud.icloud-photos.query-parser.CPLAsset#parsefromquery)

## Constructors

### constructor

• **new CPLAsset**()

## Properties

### adjustmentType

• `Optional` **adjustmentType**: `string`

Name of the application that made changes to the file

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:98](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/query-parser.ts#L98)

___

### favorite

• **favorite**: `number`

If the resource is favorite, '1' if 'true'

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:114](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/query-parser.ts#L114)

___

### masterRef

• **masterRef**: `string`

The hash of a CPLMaster record

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:102](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/query-parser.ts#L102)

___

### modified

• **modified**: `number`

Timestamp in nanoseconds since epoch

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:118](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/query-parser.ts#L118)

___

### recordName

• **recordName**: `string`

UUID of the asset

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:94](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/query-parser.ts#L94)

___

### resource

• **resource**: [`AssetID`](../wiki/lib.icloud.icloud-photos.query-parser.AssetID)

The 'current' resource

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:106](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/query-parser.ts#L106)

___

### resourceType

• **resourceType**: `string`

The type of resource

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:110](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/query-parser.ts#L110)

___

### zoneName

• **zoneName**: `string`

The zone name where the asset resides

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:123](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/query-parser.ts#L123)

## Methods

### parseFromQuery

▸ `Static` **parseFromQuery**(`cplRecord`): [`CPLAsset`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAsset)

Parses from a record sourced through the API

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cplRecord` | `unknown` | The plain JSON object, as returned by the API |

#### Returns

[`CPLAsset`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAsset)

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:129](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/query-parser.ts#L129)
