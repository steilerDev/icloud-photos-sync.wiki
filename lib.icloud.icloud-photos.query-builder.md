# Module: lib/icloud/icloud-photos/query-builder

## Table of contents

### Variables

- [DESIRED\_KEYS](../wiki/lib.icloud.icloud-photos.query-builder#desired_keys)
- [QUERY\_KEYS](../wiki/lib.icloud.icloud-photos.query-builder#query_keys)
- [RECORD\_TYPES](../wiki/lib.icloud.icloud-photos.query-builder#record_types)

### Functions

- [getDirectionFilterForDirection](../wiki/lib.icloud.icloud-photos.query-builder#getdirectionfilterfordirection)
- [getIndexCountFilter](../wiki/lib.icloud.icloud-photos.query-builder#getindexcountfilter)
- [getParentFilterforParentId](../wiki/lib.icloud.icloud-photos.query-builder#getparentfilterforparentid)
- [getStartRankFilterForStartRank](../wiki/lib.icloud.icloud-photos.query-builder#getstartrankfilterforstartrank)

## Variables

### DESIRED\_KEYS

• `Const` **DESIRED\_KEYS**: `Object`

All relevant desired keys as provided to the backend

#### Type declaration

| Name | Type |
| :------ | :------ |
| `ADJUSTMENT_TYPE` | `string` |
| `ALBUM_TYPE` | `string` |
| `ENCODED_ALBUM_NAME` | `string` |
| `ENCODED_FILE_NAME` | `string` |
| `FAVORITE` | `string` |
| `IS_DELETED` | `string` |
| `IS_HIDDEN` | `string` |
| `JPEG_RESOURCE` | `string` |
| `JPEG_RESOURCE_FILE_TYPE` | `string` |
| `MASTER_REF` | `string` |
| `ORIGINAL_RESOURCE` | `string` |
| `ORIGINAL_RESOURCE_FILE_TYPE` | `string` |
| `PARENT_ID` | `string` |
| `RECORD_NAME` | `string` |
| `VIDEO_RESOURCE` | `string` |
| `VIDEO_RESOURCE_FILE_TYPE` | `string` |

#### Defined in

[lib/icloud/icloud-photos/query-builder.ts:22](https://github.com/steilerDev/icloud-photos-sync/blob/9492d82/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-builder.ts#L22)

___

### QUERY\_KEYS

• `Const` **QUERY\_KEYS**: `string`[]

Desired keys, requested in queries in order for this application to be functioning

#### Defined in

[lib/icloud/icloud-photos/query-builder.ts:45](https://github.com/steilerDev/icloud-photos-sync/blob/9492d82/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-builder.ts#L45)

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

[lib/icloud/icloud-photos/query-builder.ts:8](https://github.com/steilerDev/icloud-photos-sync/blob/9492d82/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-builder.ts#L8)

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

[lib/icloud/icloud-photos/query-builder.ts:82](https://github.com/steilerDev/icloud-photos-sync/blob/9492d82/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-builder.ts#L82)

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

[lib/icloud/icloud-photos/query-builder.ts:114](https://github.com/steilerDev/icloud-photos-sync/blob/9492d82/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-builder.ts#L114)

___

### getParentFilterforParentId

▸ **getParentFilterforParentId**(`parentId`): `any`

Builds a filter, that reduce the query based on the parentId

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `parentId` | `string` | The parentId (record name) of the parent album |

#### Returns

`any`

The filter required to perform a query

#### Defined in

[lib/icloud/icloud-photos/query-builder.ts:66](https://github.com/steilerDev/icloud-photos-sync/blob/9492d82/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-builder.ts#L66)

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

[lib/icloud/icloud-photos/query-builder.ts:98](https://github.com/steilerDev/icloud-photos-sync/blob/9492d82/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-builder.ts#L98)
