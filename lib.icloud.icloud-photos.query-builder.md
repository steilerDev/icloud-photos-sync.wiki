# Module: lib/icloud/icloud-photos/query-builder

## Table of contents

### Variables

- [QUERY\_KEYS](../wiki/lib.icloud.icloud-photos.query-builder#query_keys)
- [RECORD\_TYPES](../wiki/lib.icloud.icloud-photos.query-builder#record_types)

### Functions

- [getDirectionFilterForDirection](../wiki/lib.icloud.icloud-photos.query-builder#getdirectionfilterfordirection)
- [getIndexCountFilter](../wiki/lib.icloud.icloud-photos.query-builder#getindexcountfilter)
- [getIsDeletedField](../wiki/lib.icloud.icloud-photos.query-builder#getisdeletedfield)
- [getParentFilterForParentId](../wiki/lib.icloud.icloud-photos.query-builder#getparentfilterforparentid)
- [getStartRankFilterForStartRank](../wiki/lib.icloud.icloud-photos.query-builder#getstartrankfilterforstartrank)

## Variables

### QUERY\_KEYS

• `Const` **QUERY\_KEYS**: `string`[]

Desired keys, requested in queries in order for this application to be functioning

#### Defined in

[src/lib/icloud/icloud-photos/query-builder.ts:41](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/query-builder.ts#L41)

___

### RECORD\_TYPES

• `Const` **RECORD\_TYPES**: `Object`

All relevant record types for this application

#### Type declaration

| Name | Type |
| :------ | :------ |
| `ALBUM_RECORDS` | `string` |
| `ALL_PHOTOS` | `string` |
| `CONTAINER_RELATION` | `string` |
| `INDEX_COUNT` | `string` |
| `PHOTO_ALBUM_RECORD` | `string` |
| `PHOTO_ASSET_RECORD` | `string` |
| `PHOTO_MASTER_RECORD` | `string` |
| `PHOTO_RECORDS` | `string` |

#### Defined in

[src/lib/icloud/icloud-photos/query-builder.ts:8](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/query-builder.ts#L8)

## Functions

### getDirectionFilterForDirection

▸ **getDirectionFilterForDirection**(`direction?`): `any`

Builds a filter, that defines the sorting of the query

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `direction` | `string` | Optionally the direction of the filter ('ASCENDING' by default) |

#### Returns

`any`

The filter required to perform a query

#### Defined in

[src/lib/icloud/icloud-photos/query-builder.ts:78](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/query-builder.ts#L78)

___

### getIndexCountFilter

▸ **getIndexCountFilter**(`parentId?`): `any`

Builds a filter, that will request the index count of a given folder, if parentId is undefined, all photos will be queried

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `parentId?` | `string` | The parentId of the folder |

#### Returns

`any`

The filter object

#### Defined in

[src/lib/icloud/icloud-photos/query-builder.ts:110](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/query-builder.ts#L110)

___

### getIsDeletedField

▸ **getIsDeletedField**(`value?`): `any`

Creates the operations field for isDeleted

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `value` | `number` | `1` |

#### Returns

`any`

The formatted field

#### Defined in

[src/lib/icloud/icloud-photos/query-builder.ts:137](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/query-builder.ts#L137)

___

### getParentFilterForParentId

▸ **getParentFilterForParentId**(`parentId`): `any`

Builds a filter, that reduce the query based on the parentId

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `parentId` | `string` | The parentId (record name) of the parent album |

#### Returns

`any`

The filter required to perform a query

#### Defined in

[src/lib/icloud/icloud-photos/query-builder.ts:62](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/query-builder.ts#L62)

___

### getStartRankFilterForStartRank

▸ **getStartRankFilterForStartRank**(`startRank`): `any`

Builds a filter, that will define the start rank of the query

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `startRank` | `number` | The startRank/index of the query |

#### Returns

`any`

The filter object

#### Defined in

[src/lib/icloud/icloud-photos/query-builder.ts:94](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/icloud-photos/query-builder.ts#L94)
