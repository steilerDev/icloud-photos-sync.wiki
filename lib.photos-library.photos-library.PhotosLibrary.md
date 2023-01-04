# Class: PhotosLibrary

[lib/photos-library/photos-library](../wiki/lib.photos-library.photos-library).PhotosLibrary

This class holds the local data structure

## Hierarchy

- `EventEmitter`

  ↳ **`PhotosLibrary`**

## Table of contents

### Constructors

- [constructor](../wiki/lib.photos-library.photos-library.PhotosLibrary#constructor)

### Properties

- [archiveDir](../wiki/lib.photos-library.photos-library.PhotosLibrary#archivedir)
- [assetDir](../wiki/lib.photos-library.photos-library.PhotosLibrary#assetdir)
- [logger](../wiki/lib.photos-library.photos-library.PhotosLibrary#logger)
- [photoDataDir](../wiki/lib.photos-library.photos-library.PhotosLibrary#photodatadir)
- [stashDir](../wiki/lib.photos-library.photos-library.PhotosLibrary#stashdir)

### Methods

- [cleanArchivedOrphans](../wiki/lib.photos-library.photos-library.PhotosLibrary#cleanarchivedorphans)
- [deleteAlbum](../wiki/lib.photos-library.photos-library.PhotosLibrary#deletealbum)
- [deleteAsset](../wiki/lib.photos-library.photos-library.PhotosLibrary#deleteasset)
- [findAlbumByUUIDInPath](../wiki/lib.photos-library.photos-library.PhotosLibrary#findalbumbyuuidinpath)
- [findAlbumPaths](../wiki/lib.photos-library.photos-library.PhotosLibrary#findalbumpaths)
- [findStashAlbumPaths](../wiki/lib.photos-library.photos-library.PhotosLibrary#findstashalbumpaths)
- [getFullPathAndCreate](../wiki/lib.photos-library.photos-library.PhotosLibrary#getfullpathandcreate)
- [linkAlbumAssets](../wiki/lib.photos-library.photos-library.PhotosLibrary#linkalbumassets)
- [loadAlbum](../wiki/lib.photos-library.photos-library.PhotosLibrary#loadalbum)
- [loadAlbums](../wiki/lib.photos-library.photos-library.PhotosLibrary#loadalbums)
- [loadAssets](../wiki/lib.photos-library.photos-library.PhotosLibrary#loadassets)
- [movePathTuple](../wiki/lib.photos-library.photos-library.PhotosLibrary#movepathtuple)
- [readAlbumTypeFromPath](../wiki/lib.photos-library.photos-library.PhotosLibrary#readalbumtypefrompath)
- [readFolderFromDisk](../wiki/lib.photos-library.photos-library.PhotosLibrary#readfolderfromdisk)
- [removeDeadSymlink](../wiki/lib.photos-library.photos-library.PhotosLibrary#removedeadsymlink)
- [retrieveStashedAlbum](../wiki/lib.photos-library.photos-library.PhotosLibrary#retrievestashedalbum)
- [stashArchivedAlbum](../wiki/lib.photos-library.photos-library.PhotosLibrary#stasharchivedalbum)
- [verifyAsset](../wiki/lib.photos-library.photos-library.PhotosLibrary#verifyasset)
- [writeAlbum](../wiki/lib.photos-library.photos-library.PhotosLibrary#writealbum)
- [writeAsset](../wiki/lib.photos-library.photos-library.PhotosLibrary#writeasset)

## Constructors

### constructor

• **new PhotosLibrary**(`app`)

Creates the local PhotoLibrary, based on the provided CLI options

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `app` | [`iCloudApp`](../wiki/app.icloud-app.iCloudApp) | The app object holding CLI options |

#### Overrides

EventEmitter.constructor

#### Defined in

[src/lib/photos-library/photos-library.ts:50](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L50)

## Properties

### archiveDir

• **archiveDir**: `string`

The full path to the sub-dir within 'photoDataDir', containing all archived folders, who have been deleted on the backend

#### Defined in

[src/lib/photos-library/photos-library.ts:39](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L39)

___

### assetDir

• **assetDir**: `string`

The full path to the sub-dir within 'photoDataDir', containing all assets

#### Defined in

[src/lib/photos-library/photos-library.ts:34](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L34)

___

### logger

• `Private` **logger**: `Logger`

Default logger for the class

#### Defined in

[src/lib/photos-library/photos-library.ts:24](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L24)

___

### photoDataDir

• **photoDataDir**: `string`

The full path to the data dir, where all information & data is persisted

#### Defined in

[src/lib/photos-library/photos-library.ts:29](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L29)

___

### stashDir

• **stashDir**: `string`

The full path to the sub-dir within 'archiveDir', containing temporarily stashed albums

#### Defined in

[src/lib/photos-library/photos-library.ts:44](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L44)

## Methods

### cleanArchivedOrphans

▸ **cleanArchivedOrphans**(): `Promise`<`void`\>

This function will look for orphaned albums and remove the unnecessary UUID links to make them more manageable

#### Returns

`Promise`<`void`\>

#### Defined in

[src/lib/photos-library/photos-library.ts:499](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L499)

___

### deleteAlbum

▸ **deleteAlbum**(`album`): `void`

Deletes the given album. The folder will only be deleted, if it contains no 'real' files

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `album` | [`Album`](../wiki/lib.photos-library.model.album.Album) | The album that needs to be removed |

#### Returns

`void`

#### Defined in

[src/lib/photos-library/photos-library.ts:412](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L412)

___

### deleteAsset

▸ **deleteAsset**(`asset`): `Promise`<`void`\>

Deletes the specified asset from disk

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `asset` | [`Asset`](../wiki/lib.photos-library.model.asset.Asset) | The asset that needs to be removed |

#### Returns

`Promise`<`void`\>

A promise, that resolves once the asset was deleted from disk

#### Defined in

[src/lib/photos-library/photos-library.ts:257](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L257)

___

### findAlbumByUUIDInPath

▸ **findAlbumByUUIDInPath**(`albumUUID`, `rootPath`): `string`

Finds a given album in a given path (as long as it is within the directory tree)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `albumUUID` | `string` | The UUID of the album |
| `rootPath` | `string` | The path in which the album should be searched |

#### Returns

`string`

The path to the album, relative to the provided path, or the empty string if the album could not be found, or the full path including photoDataDir, if _rootPath was undefined

#### Defined in

[src/lib/photos-library/photos-library.ts:318](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L318)

___

### findAlbumPaths

▸ **findAlbumPaths**(`album`): [`PathTuple`](../wiki/lib.photos-library.photos-library#pathtuple)

Finds the absolute paths of the folder pair for a given album
The path is created, by finding the parent on filesystem. The folder paths do not necessarily exist, the parent path needs to exist.

**`Throws`**

An error, if the parent path cannot be found

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `album` | [`Album`](../wiki/lib.photos-library.model.album.Album) | The album |

#### Returns

[`PathTuple`](../wiki/lib.photos-library.photos-library#pathtuple)

A tuple containing the albumNamePath, uuidPath

#### Defined in

[src/lib/photos-library/photos-library.ts:281](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L281)

___

### findStashAlbumPaths

▸ **findStashAlbumPaths**(`album`): [`PathTuple`](../wiki/lib.photos-library.photos-library#pathtuple)

Creates a path tuple containing the full path to the stashed album

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `album` | [`Album`](../wiki/lib.photos-library.model.album.Album) | The album within the stash |

#### Returns

[`PathTuple`](../wiki/lib.photos-library.photos-library#pathtuple)

A PathTuple containing the name based and UUID based path (not validated)

#### Defined in

[src/lib/photos-library/photos-library.ts:306](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L306)

___

### getFullPathAndCreate

▸ **getFullPathAndCreate**(`subpaths`): `string`

Joins the subpaths & photosDataDir together (if photosDataDir is set) and creates the folder if it does not exist

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `subpaths` | `string`[] | An array of subpaths |

#### Returns

`string`

The full path

#### Defined in

[src/lib/photos-library/photos-library.ts:63](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L63)

___

### linkAlbumAssets

▸ **linkAlbumAssets**(`album`, `albumPath`): `void`

Links the assets for the given album

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `album` | [`Album`](../wiki/lib.photos-library.model.album.Album) | Album holding information about the linked assets |
| `albumPath` | `string` | Album path to link assets to |

#### Returns

`void`

#### Defined in

[src/lib/photos-library/photos-library.ts:384](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L384)

___

### loadAlbum

▸ **loadAlbum**(`album`, `albumPath`): `Promise`<[`Album`](../wiki/lib.photos-library.model.album.Album)[]\>

Loads the content of a given album from disc (and recursively does that for all child items)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `album` | [`Album`](../wiki/lib.photos-library.model.album.Album) | The album that needs to be loaded, containing a filepath |
| `albumPath` | `string` | - |

#### Returns

`Promise`<[`Album`](../wiki/lib.photos-library.model.album.Album)[]\>

An array of loaded albums, including the provided one and all its child items

#### Defined in

[src/lib/photos-library/photos-library.ts:115](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L115)

___

### loadAlbums

▸ **loadAlbums**(): `Promise`<[`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>\>

Recursively loads all albums from disk

#### Returns

`Promise`<[`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>\>

A structured list of albums, as they are currently present on disk

#### Defined in

[src/lib/photos-library/photos-library.ts:100](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L100)

___

### loadAssets

▸ **loadAssets**(): `Promise`<[`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\>\>

Loads all assets from disk

#### Returns

`Promise`<[`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\>\>

A structured list of assets, as they are currently present on disk

#### Defined in

[src/lib/photos-library/photos-library.ts:77](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L77)

___

### movePathTuple

▸ **movePathTuple**(`src`, `dest`): `void`

Moves & re-links the path tuple - if named path cannot be found, unlinking will be ignored

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `src` | [`PathTuple`](../wiki/lib.photos-library.photos-library#pathtuple) | The source of folders |
| `dest` | [`PathTuple`](../wiki/lib.photos-library.photos-library#pathtuple) | The destination of folders |

#### Returns

`void`

#### Defined in

[src/lib/photos-library/photos-library.ts:467](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L467)

___

### readAlbumTypeFromPath

▸ **readAlbumTypeFromPath**(`path`): `Promise`<[`AlbumType`](../wiki/lib.photos-library.model.album.AlbumType)\>

Derives the album type of a given folder, based on its content

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `path` | `string` | The path to the folder on disk |

#### Returns

`Promise`<[`AlbumType`](../wiki/lib.photos-library.model.album.AlbumType)\>

The album type of the folder

#### Defined in

[src/lib/photos-library/photos-library.ts:201](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L201)

___

### readFolderFromDisk

▸ **readFolderFromDisk**(`folderName`, `parentFolderPath`, `parentUUID`): `Promise`<[[`Album`](../wiki/lib.photos-library.model.album.Album), `string`]\>

Creates a shallow album, by reading the basic information from disk

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `folderName` | `string` | The foldername that will link to the uuid |
| `parentFolderPath` | `string` | The path of the parent's folder |
| `parentUUID` | `string` | The parent Album UUID |

#### Returns

`Promise`<[[`Album`](../wiki/lib.photos-library.model.album.Album), `string`]\>

The shallow Album and its path

#### Defined in

[src/lib/photos-library/photos-library.ts:187](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L187)

___

### removeDeadSymlink

▸ **removeDeadSymlink**(`symlinkPath`, `cause?`): `Promise`<`void`\>

Will try and remove a dead symlink

**`Throws`**

A LibraryError in case the provided path is NOT a dead symlink

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `symlinkPath` | `string` | Location of the potential dead symlink |
| `cause?` | `Error` | Optional cause of the execution of this function |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/lib/photos-library/photos-library.ts:166](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L166)

___

### retrieveStashedAlbum

▸ **retrieveStashedAlbum**(`album`): `void`

Tries to retrieve a previously stashed archived album

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `album` | [`Album`](../wiki/lib.photos-library.model.album.Album) | The album that needs to be retrieved |

#### Returns

`void`

#### Defined in

[src/lib/photos-library/photos-library.ts:454](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L454)

___

### stashArchivedAlbum

▸ **stashArchivedAlbum**(`album`): `void`

Stashes an archived album in case it was deleted/moved in the remote library

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `album` | [`Album`](../wiki/lib.photos-library.model.album.Album) | The album that needs to be stashed |

#### Returns

`void`

#### Defined in

[src/lib/photos-library/photos-library.ts:442](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L442)

___

### verifyAsset

▸ **verifyAsset**(`asset`): `boolean`

Verifies if a given Asset object is present on disk

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `asset` | [`Asset`](../wiki/lib.photos-library.model.asset.Asset) | The asset to verify |

#### Returns

`boolean`

True, if the Asset object is present on disk

#### Defined in

[src/lib/photos-library/photos-library.ts:267](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L267)

___

### writeAlbum

▸ **writeAlbum**(`album`): `void`

Writes a given album to disk & links the necessary assets

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `album` | [`Album`](../wiki/lib.photos-library.model.album.Album) | The album to be written to disk |

#### Returns

`void`

#### Defined in

[src/lib/photos-library/photos-library.ts:360](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L360)

___

### writeAsset

▸ **writeAsset**(`asset`, `response`): `Promise`<`void`\>

Writes the contents of the Axios response (as stream) to the filesystem, based on the associated Asset

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `asset` | [`Asset`](../wiki/lib.photos-library.model.asset.Asset) | The asset associated to the request |
| `response` | `AxiosResponse`<`any`, `any`\> | The response -as a stream- containing the data of the asset |

#### Returns

`Promise`<`void`\>

A promise, that resolves once this asset was written to disk and verified

#### Defined in

[src/lib/photos-library/photos-library.ts:235](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/photos-library/photos-library.ts#L235)
