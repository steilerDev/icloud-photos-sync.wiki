# Class: CPLAlbum

[lib/icloud/icloud-photos/query-parser](../wiki/lib.icloud.icloud-photos.query-parser).CPLAlbum

CPLAlbum is the representation of either a folder or an album. It might contains a list of assets.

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

[src/lib/icloud/icloud-photos/query-parser.ts:309](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/lib/icloud/icloud-photos/query-parser.ts#L309)

___

### albumType

• **albumType**: `number`

AlbumType representation (e.g. Album or Folder)

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:305](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/lib/icloud/icloud-photos/query-parser.ts#L305)

___

### assets

• `Optional` **assets**: `Promise`<[`AlbumAssets`](../wiki/lib.photos-library.model.album#albumassets)\>

A list of assets contained in this album

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:321](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/lib/icloud/icloud-photos/query-parser.ts#L321)

___

### modified

• **modified**: `number`

Timestamp in nanoseconds since epoch

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:317](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/lib/icloud/icloud-photos/query-parser.ts#L317)

___

### parentId

• **parentId**: `string`

The UUID of the parent folder

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:313](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/lib/icloud/icloud-photos/query-parser.ts#L313)

___

### recordName

• **recordName**: `string`

UUID of the album

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:301](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/lib/icloud/icloud-photos/query-parser.ts#L301)

## Methods

### parseFromQuery

▸ `Static` **parseFromQuery**(`cplRecord`, `assets?`): [`CPLAlbum`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum)

#### Parameters

| Name | Type |
| :------ | :------ |
| `cplRecord` | `unknown` |
| `assets?` | `Promise`<[`AlbumAssets`](../wiki/lib.photos-library.model.album#albumassets)\> |

#### Returns

[`CPLAlbum`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum)

#### Defined in

[src/lib/icloud/icloud-photos/query-parser.ts:323](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/lib/icloud/icloud-photos/query-parser.ts#L323)
