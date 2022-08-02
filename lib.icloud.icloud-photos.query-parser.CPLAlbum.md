# Class: CPLAlbum

[lib/icloud/icloud-photos/query-parser](../wiki/lib.icloud.icloud-photos.query-parser).CPLAlbum

CPLAlbum is the represantation of either a folder or an album. It might contains a list of assets.

## Table of contents

### Constructors

- [constructor](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum#constructor)

### Properties

- [albumNameEnc](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum#albumnameenc)
- [albumType](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum#albumtype)
- [assets](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum#assets)
- [modified](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum#modified)
- [parentId](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum#parentid)
- [recordName](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum#recordname)

### Methods

- [parseFromQuery](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum#parsefromquery)

## Constructors

### constructor

• **new CPLAlbum**()

## Properties

### albumNameEnc

• **albumNameEnc**: `string`

Base64 encoded album name

#### Defined in

[lib/icloud/icloud-photos/query-parser.ts:186](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-parser.ts#L186)

___

### albumType

• **albumType**: `number`

AlbumType represantion (e.g. Album or Folder)

#### Defined in

[lib/icloud/icloud-photos/query-parser.ts:182](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-parser.ts#L182)

___

### assets

• **assets**: `Promise`<[`AlbumAssets`](../wiki/lib.photos-library.model.album#albumassets)\>

A list of assets contained in this album

#### Defined in

[lib/icloud/icloud-photos/query-parser.ts:198](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-parser.ts#L198)

___

### modified

• **modified**: `number`

Timestamp in nanoseconds since epoch

#### Defined in

[lib/icloud/icloud-photos/query-parser.ts:194](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-parser.ts#L194)

___

### parentId

• **parentId**: `string`

The UUID of the parent folder

#### Defined in

[lib/icloud/icloud-photos/query-parser.ts:190](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-parser.ts#L190)

___

### recordName

• **recordName**: `string`

UUID of the album

#### Defined in

[lib/icloud/icloud-photos/query-parser.ts:178](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-parser.ts#L178)

## Methods

### parseFromQuery

▸ `Static` **parseFromQuery**(`cplRecord`, `assets?`): [`CPLAlbum`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum)

#### Parameters

| Name | Type |
| :------ | :------ |
| `cplRecord` | `any` |
| `assets?` | `Promise`<[`AlbumAssets`](../wiki/lib.photos-library.model.album#albumassets)\> |

#### Returns

[`CPLAlbum`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum)

#### Defined in

[lib/icloud/icloud-photos/query-parser.ts:200](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/query-parser.ts#L200)
