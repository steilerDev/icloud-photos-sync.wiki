# Class: PhotosLibrary

[lib/photos-library/photos-library](../wiki/lib.photos-library.photos-library).PhotosLibrary

This class holds the local data structure

## Table of contents

### Constructors

- [constructor](../wiki/lib.photos-library.photos-library.PhotosLibrary#constructor)

### Properties

- [assetDir](../wiki/lib.photos-library.photos-library.PhotosLibrary#assetdir)
- [logger](../wiki/lib.photos-library.photos-library.PhotosLibrary#logger)
- [photoDataDir](../wiki/lib.photos-library.photos-library.PhotosLibrary#photodatadir)

### Methods

- [getProcessingQueues](../wiki/lib.photos-library.photos-library.PhotosLibrary#getprocessingqueues)
- [loadAlbum](../wiki/lib.photos-library.photos-library.PhotosLibrary#loadalbum)
- [loadAlbums](../wiki/lib.photos-library.photos-library.PhotosLibrary#loadalbums)
- [loadAssets](../wiki/lib.photos-library.photos-library.PhotosLibrary#loadassets)
- [readAlbumTypeFromPath](../wiki/lib.photos-library.photos-library.PhotosLibrary#readalbumtypefrompath)

## Constructors

### constructor

• **new PhotosLibrary**(`cliOpts`)

Creates the local PhotoLibrary, based on the provided CLI options

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cliOpts` | `OptionValues` | The read CLI options |

#### Defined in

[lib/photos-library/photos-library.ts:34](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/photos-library.ts#L34)

## Properties

### assetDir

• **assetDir**: `string`

The full path to the sub-dir within 'photoDataDir', containing all assets

#### Defined in

[lib/photos-library/photos-library.ts:28](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/photos-library.ts#L28)

___

### logger

• `Private` **logger**: `Logger`

Default logger for the class

#### Defined in

[lib/photos-library/photos-library.ts:18](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/photos-library.ts#L18)

___

### photoDataDir

• **photoDataDir**: `string`

The full path to the data dir, where all information & data is persisted

#### Defined in

[lib/photos-library/photos-library.ts:23](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/photos-library.ts#L23)

## Methods

### getProcessingQueues

▸ **getProcessingQueues**<`T`\>(`remoteEnties`, `localEntities`): [`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<`T`\>

This function diffs two entity arrays (can be either Albums or Assets) and returns the corresponding processing queue

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `remoteEnties` | [`PEntity`](../wiki/lib.photos-library.model.photos-entity.PEntity)<`T`\>[] | The entities fetched from a remote state |
| `localEntities` | [`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<`T`\> | The local entities as read from disk |

#### Returns

[`PLibraryProcessingQueues`](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)<`T`\>

A processing queue, containing the entities that needs to be deleted, added and kept. In the case of albums, this will not take hierarchical dependencies into consideration

#### Defined in

[lib/photos-library/photos-library.ts:168](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/photos-library.ts#L168)

___

### loadAlbum

▸ `Private` **loadAlbum**(`album`): `Promise`<[`Album`](../wiki/lib.photos-library.model.album.Album)[]\>

Loads the content of a given album from disc (and recursively does that for all child items)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `album` | [`Album`](../wiki/lib.photos-library.model.album.Album) | The album that needs to be loaded, containing a filepath |

#### Returns

`Promise`<[`Album`](../wiki/lib.photos-library.model.album.Album)[]\>

An array of loaded albums, including the provided one and all its child items

#### Defined in

[lib/photos-library/photos-library.ts:86](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/photos-library.ts#L86)

___

### loadAlbums

▸ **loadAlbums**(): `Promise`<[`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>\>

Recursively loads all albums from disk

#### Returns

`Promise`<[`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>\>

A structured list of albums, as they are currently present on disk

#### Defined in

[lib/photos-library/photos-library.ts:71](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/photos-library.ts#L71)

___

### loadAssets

▸ **loadAssets**(): `Promise`<[`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\>\>

Loads all assets from disk

#### Returns

`Promise`<[`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\>\>

A structured list of assets, as they are currently present on disk

#### Defined in

[lib/photos-library/photos-library.ts:52](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/photos-library.ts#L52)

___

### readAlbumTypeFromPath

▸ `Private` **readAlbumTypeFromPath**(`path`): `Promise`<[`AlbumType`](../wiki/lib.photos-library.model.album.AlbumType)\>

Derives the album type of a given folder, based on its content

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `path` | `string` | The path to the folder on disk |

#### Returns

`Promise`<[`AlbumType`](../wiki/lib.photos-library.model.album.AlbumType)\>

The album type of the folder

#### Defined in

[lib/photos-library/photos-library.ts:134](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/photos-library/photos-library.ts#L134)
