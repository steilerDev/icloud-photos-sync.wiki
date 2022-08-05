# Class: Album

[lib/photos-library/model/album](../wiki/lib.photos-library.model.album).Album

This class represents a photo album within the library

## Implements

- [`PEntity`](../wiki/lib.photos-library.model.photos-entity.PEntity)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>

## Table of contents

### Constructors

- [constructor](../wiki/lib.photos-library.model.album.Album#constructor)

### Properties

- [albumName](../wiki/lib.photos-library.model.album.Album#albumname)
- [albumPath](../wiki/lib.photos-library.model.album.Album#albumpath)
- [albumType](../wiki/lib.photos-library.model.album.Album#albumtype)
- [assets](../wiki/lib.photos-library.model.album.Album#assets)
- [parentAlbumUUID](../wiki/lib.photos-library.model.album.Album#parentalbumuuid)
- [uuid](../wiki/lib.photos-library.model.album.Album#uuid)

### Methods

- [assetsEqual](../wiki/lib.photos-library.model.album.Album#assetsequal)
- [equal](../wiki/lib.photos-library.model.album.Album#equal)
- [getDisplayName](../wiki/lib.photos-library.model.album.Album#getdisplayname)
- [getSanitizedFilename](../wiki/lib.photos-library.model.album.Album#getsanitizedfilename)
- [getUUID](../wiki/lib.photos-library.model.album.Album#getuuid)
- [hasAncestor](../wiki/lib.photos-library.model.album.Album#hasancestor)
- [unpack](../wiki/lib.photos-library.model.album.Album#unpack)
- [fromCPL](../wiki/lib.photos-library.model.album.Album#fromcpl)
- [getRootAlbum](../wiki/lib.photos-library.model.album.Album#getrootalbum)

## Constructors

### constructor

• **new Album**(`uuid`, `albumType`, `albumName`, `parentAlbumUUID`, `albumPath?`)

Constructs a new album

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `uuid` | `string` | The UUID of the album |
| `albumType` | [`AlbumType`](../wiki/lib.photos-library.model.album.AlbumType) | The album type of the album |
| `albumName` | `string` | The album name of the album |
| `parentAlbumUUID` | `string` | - |
| `albumPath?` | `string` | Optionally, the full path to the album on disk |

#### Defined in

[lib/photos-library/model/album.ts:58](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/album.ts#L58)

## Properties

### albumName

• **albumName**: `string`

The name of this album

#### Defined in

[lib/photos-library/model/album.ts:36](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/album.ts#L36)

___

### albumPath

• `Optional` **albumPath**: `string`

If this class is loaded from disk, the path will be populated

#### Defined in

[lib/photos-library/model/album.ts:40](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/album.ts#L40)

___

### albumType

• **albumType**: [`AlbumType`](../wiki/lib.photos-library.model.album.AlbumType)

Album type of this album

#### Defined in

[lib/photos-library/model/album.ts:32](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/album.ts#L32)

___

### assets

• **assets**: [`AlbumAssets`](../wiki/lib.photos-library.model.album#albumassets)

Assets, where the key is the uuid & the value the filename

#### Defined in

[lib/photos-library/model/album.ts:44](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/album.ts#L44)

___

### parentAlbumUUID

• **parentAlbumUUID**: `string`

UUID of parent folder

#### Defined in

[lib/photos-library/model/album.ts:48](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/album.ts#L48)

___

### uuid

• **uuid**: `string`

UUID of this album

#### Defined in

[lib/photos-library/model/album.ts:28](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/album.ts#L28)

## Methods

### assetsEqual

▸ **assetsEqual**(`assets`): `boolean`

Checks of the assets, attached to this album are equal to the provided assets

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `assets` | [`AlbumAssets`](../wiki/lib.photos-library.model.album#albumassets) | The list of assets to compare to |

#### Returns

`boolean`

True, if the assets are equal (order does not matter)

#### Defined in

[lib/photos-library/model/album.ts:135](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/album.ts#L135)

___

### equal

▸ **equal**(`album`): `boolean`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `album` | [`Album`](../wiki/lib.photos-library.model.album.Album) | An album to compare to this instance |

#### Returns

`boolean`

True if provided album is equal to this instance (based on UUID, AlbumType, AlbumName, Parent UUID & list of associated assets)

#### Implementation of

[PEntity](../wiki/lib.photos-library.model.photos-entity.PEntity).[equal](../wiki/lib.photos-library.model.photos-entity.PEntity#equal)

#### Defined in

[lib/photos-library/model/album.ts:121](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/album.ts#L121)

___

### getDisplayName

▸ **getDisplayName**(): `string`

#### Returns

`string`

The display name of this album instance

#### Implementation of

[PEntity](../wiki/lib.photos-library.model.photos-entity.PEntity).[getDisplayName](../wiki/lib.photos-library.model.photos-entity.PEntity#getdisplayname)

#### Defined in

[lib/photos-library/model/album.ts:71](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/album.ts#L71)

___

### getSanitizedFilename

▸ **getSanitizedFilename**(): `string`

#### Returns

`string`

A valid filename, that will be used to store the album on disk

#### Defined in

[lib/photos-library/model/album.ts:79](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/album.ts#L79)

___

### getUUID

▸ **getUUID**(): `string`

#### Returns

`string`

The UUID of this album instance

#### Implementation of

[PEntity](../wiki/lib.photos-library.model.photos-entity.PEntity).[getUUID](../wiki/lib.photos-library.model.photos-entity.PEntity#getuuid)

#### Defined in

[lib/photos-library/model/album.ts:87](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/album.ts#L87)

___

### hasAncestor

▸ **hasAncestor**(`potentialAncestor`, `fullQueue`): `boolean`

Check if a given album is in the chain of ancestors

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `potentialAncestor` | [`Album`](../wiki/lib.photos-library.model.album.Album) | The potential ancesotr for the given album |
| `fullQueue` | [`Album`](../wiki/lib.photos-library.model.album.Album)[] | - |

#### Returns

`boolean`

True if potentialAncestor is part of this album's directory tree

#### Defined in

[lib/photos-library/model/album.ts:156](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/album.ts#L156)

___

### unpack

▸ **unpack**(): [`Album`](../wiki/lib.photos-library.model.album.Album)

Function to extract a plain Album from the PEntity interface

#### Returns

[`Album`](../wiki/lib.photos-library.model.album.Album)

- The plain Album object

#### Implementation of

[PEntity](../wiki/lib.photos-library.model.photos-entity.PEntity).[unpack](../wiki/lib.photos-library.model.photos-entity.PEntity#unpack)

#### Defined in

[lib/photos-library/model/album.ts:146](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/album.ts#L146)

___

### fromCPL

▸ `Static` **fromCPL**(`cplAlbum`): `Promise`<[`Album`](../wiki/lib.photos-library.model.album.Album)\>

Creates an album form a CPLAlbum instance (as returned from the backend)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cplAlbum` | [`CPLAlbum`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum) | The album retrieved from the backend |

#### Returns

`Promise`<[`Album`](../wiki/lib.photos-library.model.album.Album)\>

An Album based on the CPL object

#### Defined in

[lib/photos-library/model/album.ts:96](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/album.ts#L96)

___

### getRootAlbum

▸ `Static` **getRootAlbum**(`photoDataDir`): [`Album`](../wiki/lib.photos-library.model.album.Album)

Creates a dummy album that is used to load all other albums from disk

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `photoDataDir` | `string` | The folder path of all albums |

#### Returns

[`Album`](../wiki/lib.photos-library.model.album.Album)

The dummy album

#### Defined in

[lib/photos-library/model/album.ts:112](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/album.ts#L112)
