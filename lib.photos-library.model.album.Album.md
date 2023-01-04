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
- [albumType](../wiki/lib.photos-library.model.album.Album#albumtype)
- [assets](../wiki/lib.photos-library.model.album.Album#assets)
- [parentAlbumUUID](../wiki/lib.photos-library.model.album.Album#parentalbumuuid)
- [uuid](../wiki/lib.photos-library.model.album.Album#uuid)

### Methods

- [apply](../wiki/lib.photos-library.model.album.Album#apply)
- [assetsEqual](../wiki/lib.photos-library.model.album.Album#assetsequal)
- [equal](../wiki/lib.photos-library.model.album.Album#equal)
- [getDisplayName](../wiki/lib.photos-library.model.album.Album#getdisplayname)
- [getSanitizedFilename](../wiki/lib.photos-library.model.album.Album#getsanitizedfilename)
- [getUUID](../wiki/lib.photos-library.model.album.Album#getuuid)
- [hasAncestor](../wiki/lib.photos-library.model.album.Album#hasancestor)
- [distanceToRoot](../wiki/lib.photos-library.model.album.Album#distancetoroot)
- [fromCPL](../wiki/lib.photos-library.model.album.Album#fromcpl)
- [getRootAlbum](../wiki/lib.photos-library.model.album.Album#getrootalbum)
- [getStashAlbum](../wiki/lib.photos-library.model.album.Album#getstashalbum)

## Constructors

### constructor

• **new Album**(`uuid`, `albumType`, `albumName`, `parentAlbumUUID`)

Constructs a new album

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `uuid` | `string` | The UUID of the album |
| `albumType` | [`AlbumType`](../wiki/lib.photos-library.model.album.AlbumType) | The album type of the album |
| `albumName` | `string` | The album name of the album |
| `parentAlbumUUID` | `string` | The UUID of the parent album |

#### Defined in

[src/lib/photos-library/model/album.ts:55](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/model/album.ts#L55)

## Properties

### albumName

• **albumName**: `string`

The name of this album

#### Defined in

[src/lib/photos-library/model/album.ts:38](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/model/album.ts#L38)

___

### albumType

• **albumType**: [`AlbumType`](../wiki/lib.photos-library.model.album.AlbumType)

Album type of this album

#### Defined in

[src/lib/photos-library/model/album.ts:34](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/model/album.ts#L34)

___

### assets

• **assets**: [`AlbumAssets`](../wiki/lib.photos-library.model.album#albumassets)

Assets, where the key is the uuid & the value the filename

#### Defined in

[src/lib/photos-library/model/album.ts:42](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/model/album.ts#L42)

___

### parentAlbumUUID

• **parentAlbumUUID**: `string`

UUID of parent folder

#### Defined in

[src/lib/photos-library/model/album.ts:46](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/model/album.ts#L46)

___

### uuid

• **uuid**: `string`

UUID of this album

#### Defined in

[src/lib/photos-library/model/album.ts:30](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/model/album.ts#L30)

## Methods

### apply

▸ **apply**(`localEntity`): [`Album`](../wiki/lib.photos-library.model.album.Album)

Should only be called on a 'remote' entity. Will apply the local entity's properties to the remote one

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `localEntity` | [`Album`](../wiki/lib.photos-library.model.album.Album) | The local entity |

#### Returns

[`Album`](../wiki/lib.photos-library.model.album.Album)

This object with the applied properties

#### Implementation of

[PEntity](../wiki/lib.photos-library.model.photos-entity.PEntity).[apply](../wiki/lib.photos-library.model.photos-entity.PEntity#apply)

#### Defined in

[src/lib/photos-library/model/album.ts:155](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/model/album.ts#L155)

___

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

[src/lib/photos-library/model/album.ts:143](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/model/album.ts#L143)

___

### equal

▸ **equal**(`album`): `boolean`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `album` | [`Album`](../wiki/lib.photos-library.model.album.Album) | An album to compare to this instance |

#### Returns

`boolean`

True if provided album is equal to this instance (based on UUID, AlbumType, AlbumName, Parent UUID & list of associated assets) - In case either of the albumTypes is archived, the list of assets will be ignored

#### Implementation of

[PEntity](../wiki/lib.photos-library.model.photos-entity.PEntity).[equal](../wiki/lib.photos-library.model.photos-entity.PEntity#equal)

#### Defined in

[src/lib/photos-library/model/album.ts:124](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/model/album.ts#L124)

___

### getDisplayName

▸ **getDisplayName**(): `string`

#### Returns

`string`

The display name of this album instance

#### Implementation of

[PEntity](../wiki/lib.photos-library.model.photos-entity.PEntity).[getDisplayName](../wiki/lib.photos-library.model.photos-entity.PEntity#getdisplayname)

#### Defined in

[src/lib/photos-library/model/album.ts:67](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/model/album.ts#L67)

___

### getSanitizedFilename

▸ **getSanitizedFilename**(): `string`

#### Returns

`string`

A valid filename, that will be used to store the album on disk

#### Defined in

[src/lib/photos-library/model/album.ts:75](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/model/album.ts#L75)

___

### getUUID

▸ **getUUID**(): `string`

#### Returns

`string`

The UUID of this album instance

#### Implementation of

[PEntity](../wiki/lib.photos-library.model.photos-entity.PEntity).[getUUID](../wiki/lib.photos-library.model.photos-entity.PEntity#getuuid)

#### Defined in

[src/lib/photos-library/model/album.ts:83](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/model/album.ts#L83)

___

### hasAncestor

▸ **hasAncestor**(`potentialAncestor`, `fullQueue`): `boolean`

Check if a given album is in the chain of ancestors

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `potentialAncestor` | [`Album`](../wiki/lib.photos-library.model.album.Album) | The potential ancestor for the given album |
| `fullQueue` | [`Album`](../wiki/lib.photos-library.model.album.Album)[] | The full list of albums |

#### Returns

`boolean`

True if potentialAncestor is part of this album's directory tree

#### Defined in

[src/lib/photos-library/model/album.ts:170](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/model/album.ts#L170)

___

### distanceToRoot

▸ `Static` **distanceToRoot**(`album`, `fullQueue`): `number`

Calculates the distance to the root folder in order to compare the album's order.

**`Throws`**

A LibraryError, in case there is no link from the given album to root

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `album` | [`Album`](../wiki/lib.photos-library.model.album.Album) | The album, whose depth needs to be calculated |
| `fullQueue` | [`Album`](../wiki/lib.photos-library.model.album.Album)[] | The list of all albums |

#### Returns

`number`

The number of albums between the given album and the root album

#### Defined in

[src/lib/photos-library/model/album.ts:197](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/model/album.ts#L197)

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

[src/lib/photos-library/model/album.ts:92](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/model/album.ts#L92)

___

### getRootAlbum

▸ `Static` **getRootAlbum**(): [`Album`](../wiki/lib.photos-library.model.album.Album)

Creates a dummy root album that is used to load all other albums from disk

#### Returns

[`Album`](../wiki/lib.photos-library.model.album.Album)

The dummy root album

#### Defined in

[src/lib/photos-library/model/album.ts:107](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/model/album.ts#L107)

___

### getStashAlbum

▸ `Static` **getStashAlbum**(): [`Album`](../wiki/lib.photos-library.model.album.Album)

Creates a dummy stash album tat is used to load all albums currently within the stash album

#### Returns

[`Album`](../wiki/lib.photos-library.model.album.Album)

The dummy stash album

#### Defined in

[src/lib/photos-library/model/album.ts:115](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/model/album.ts#L115)
