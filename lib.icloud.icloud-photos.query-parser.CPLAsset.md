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

[lib/icloud/icloud-photos/query-parser.ts:62](https://github.com/steilerDev/icloud-photos-sync/blob/9492d82/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-parser.ts#L62)

___

### favorite

• **favorite**: `number`

If the ressource is faved, '1' if 'true'

#### Defined in

[lib/icloud/icloud-photos/query-parser.ts:78](https://github.com/steilerDev/icloud-photos-sync/blob/9492d82/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-parser.ts#L78)

___

### masterRef

• **masterRef**: `string`

The hash of a CPLMaster record

#### Defined in

[lib/icloud/icloud-photos/query-parser.ts:66](https://github.com/steilerDev/icloud-photos-sync/blob/9492d82/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-parser.ts#L66)

___

### modified

• **modified**: `number`

Timestamp in nanoseconds since epoch

#### Defined in

[lib/icloud/icloud-photos/query-parser.ts:82](https://github.com/steilerDev/icloud-photos-sync/blob/9492d82/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-parser.ts#L82)

___

### recordName

• **recordName**: `string`

UUID of the asset

#### Defined in

[lib/icloud/icloud-photos/query-parser.ts:58](https://github.com/steilerDev/icloud-photos-sync/blob/9492d82/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-parser.ts#L58)

___

### resource

• **resource**: [`AssetID`](../wiki/lib.icloud.icloud-photos.query-parser.AssetID)

The 'current' ressource

#### Defined in

[lib/icloud/icloud-photos/query-parser.ts:70](https://github.com/steilerDev/icloud-photos-sync/blob/9492d82/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-parser.ts#L70)

___

### resourceType

• **resourceType**: `string`

The type of ressource

#### Defined in

[lib/icloud/icloud-photos/query-parser.ts:74](https://github.com/steilerDev/icloud-photos-sync/blob/9492d82/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-parser.ts#L74)

## Methods

### parseFromQuery

▸ `Static` **parseFromQuery**(`cplRecord`): [`CPLAsset`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAsset)

Parses from a record sourced through the API

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cplRecord` | `any` | The plain JSON object, as returned by the API |

#### Returns

[`CPLAsset`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAsset)

#### Defined in

[lib/icloud/icloud-photos/query-parser.ts:88](https://github.com/steilerDev/icloud-photos-sync/blob/9492d82/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-parser.ts#L88)
