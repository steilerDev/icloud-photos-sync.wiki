# Module: lib/icloud/icloud-photos/query-builder

## Table of contents

### Enumerations

- [Zones](../wiki/lib.icloud.icloud-photos.query-builder.Zones)

### Variables

- [QUERY\_KEYS](../wiki/lib.icloud.icloud-photos.query-builder#query_keys)
- [RECORD\_TYPES](../wiki/lib.icloud.icloud-photos.query-builder#record_types)

### Functions

- [getDirectionFilterForDirection](../wiki/lib.icloud.icloud-photos.query-builder#getdirectionfilterfordirection)
- [getIndexCountFilter](../wiki/lib.icloud.icloud-photos.query-builder#getindexcountfilter)
- [getIsDeletedField](../wiki/lib.icloud.icloud-photos.query-builder#getisdeletedfield)
- [getParentFilterForParentId](../wiki/lib.icloud.icloud-photos.query-builder#getparentfilterforparentid)
- [getStartRankFilterForStartRank](../wiki/lib.icloud.icloud-photos.query-builder#getstartrankfilterforstartrank)
- [getZoneID](../wiki/lib.icloud.icloud-photos.query-builder#getzoneid)

## Variables

### QUERY\_KEYS

• `Const` **QUERY\_KEYS**: `string`[]

Desired keys, requested in queries in order for this application to be functioning

#### Defined in

[src/lib/icloud/icloud-photos/query-builder.ts:43](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/query-builder.ts#L43)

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

[src/lib/icloud/icloud-photos/query-builder.ts:10](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/query-builder.ts#L10)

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

[src/lib/icloud/icloud-photos/query-builder.ts:107](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/query-builder.ts#L107)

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

[src/lib/icloud/icloud-photos/query-builder.ts:139](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/query-builder.ts#L139)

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

[src/lib/icloud/icloud-photos/query-builder.ts:166](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/query-builder.ts#L166)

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

[src/lib/icloud/icloud-photos/query-builder.ts:91](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/query-builder.ts#L91)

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

[src/lib/icloud/icloud-photos/query-builder.ts:123](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/query-builder.ts#L123)

___

### getZoneID

▸ **getZoneID**(`zone`, `auth`): `Object`

Returns the zoneID object needed as part of requests against the iCloudPhotos backend

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `zone` | [`Zones`](../wiki/lib.icloud.icloud-photos.query-builder.Zones) | The zone details to get |
| `auth` | [`iCloudAuth`](../wiki/lib.icloud.auth.iCloudAuth) | The auth object, holding zone information |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `ownerRecordName` | `string` |
| `zoneName` | `string` |
| `zoneType` | `string` |

#### Defined in

[src/lib/icloud/icloud-photos/query-builder.ts:70](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/query-builder.ts#L70)
