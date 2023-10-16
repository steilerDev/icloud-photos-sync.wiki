# Class: PhotosLibrary

[lib/photos-library/photos-library](../wiki/lib.photos-library.photos-library).PhotosLibrary

This class holds the local data structure

## Table of contents

### Constructors

- [constructor](../wiki/lib.photos-library.photos-library.PhotosLibrary#constructor)

### Properties

- [archiveDir](../wiki/lib.photos-library.photos-library.PhotosLibrary#archivedir)
- [primaryAssetDir](../wiki/lib.photos-library.photos-library.PhotosLibrary#primaryassetdir)
- [sharedAssetDir](../wiki/lib.photos-library.photos-library.PhotosLibrary#sharedassetdir)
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
- [loadAssetsForZone](../wiki/lib.photos-library.photos-library.PhotosLibrary#loadassetsforzone)
- [movePathTuple](../wiki/lib.photos-library.photos-library.PhotosLibrary#movepathtuple)
- [readAlbumTypeFromPath](../wiki/lib.photos-library.photos-library.PhotosLibrary#readalbumtypefrompath)
- [readFolderFromDisk](../wiki/lib.photos-library.photos-library.PhotosLibrary#readfolderfromdisk)
- [removeDeadSymlink](../wiki/lib.photos-library.photos-library.PhotosLibrary#removedeadsymlink)
- [retrieveStashedAlbum](../wiki/lib.photos-library.photos-library.PhotosLibrary#retrievestashedalbum)
- [stashArchivedAlbum](../wiki/lib.photos-library.photos-library.PhotosLibrary#stasharchivedalbum)
- [verifyAsset](../wiki/lib.photos-library.photos-library.PhotosLibrary#verifyasset)
- [writeAlbum](../wiki/lib.photos-library.photos-library.PhotosLibrary#writealbum)

## Constructors

### constructor

• **new PhotosLibrary**()

Creates the local PhotoLibrary

**`Throws`**

An iCPSError if the library version does not match

#### Defined in

[lib/photos-library/photos-library.ts:43](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L43)

## Properties

### archiveDir

• **archiveDir**: `string`

The full path to the sub-dir within 'photoDataDir', containing all archived folders, who have been deleted on the backend

#### Defined in

[lib/photos-library/photos-library.ts:32](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L32)

___

### primaryAssetDir

• **primaryAssetDir**: `string`

The full path to the sub-dir within 'photoDataDir', containing all assets from the primary library

#### Defined in

[lib/photos-library/photos-library.ts:22](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L22)

___

### sharedAssetDir

• **sharedAssetDir**: `string`

The full path to the sub-dir within 'photoDataDir', containing all assets from the shared library

#### Defined in

[lib/photos-library/photos-library.ts:27](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L27)

___

### stashDir

• **stashDir**: `string`

The full path to the sub-dir within 'archiveDir', containing temporarily stashed albums

#### Defined in

[lib/photos-library/photos-library.ts:37](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L37)

## Methods

### cleanArchivedOrphans

▸ **cleanArchivedOrphans**(): `Promise`<`void`\>

This function will look for orphaned albums and remove the unnecessary UUID links to make them more manageable

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/photos-library/photos-library.ts:532](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L532)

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

**`Throws`**

An iCPSError, if the album is not empty or could not be found

#### Defined in

[lib/photos-library/photos-library.ts:430](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L430)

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

[lib/photos-library/photos-library.ts:260](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L260)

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

**`Throws`**

An iCPSError, if multiple albums with the same UUID are found

#### Defined in

[lib/photos-library/photos-library.ts:322](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L322)

___

### findAlbumPaths

▸ **findAlbumPaths**(`album`): `PathTuple`

Finds the absolute paths of the folder pair for a given album
The path is created, by finding the parent on filesystem. The folder paths do not necessarily exist, the parent path needs to exist.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `album` | [`Album`](../wiki/lib.photos-library.model.album.Album) | The album |

#### Returns

`PathTuple`

A tuple containing the albumNamePath, uuidPath

**`Throws`**

An iCPSError, if the parent path cannot be found

#### Defined in

[lib/photos-library/photos-library.ts:283](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L283)

___

### findStashAlbumPaths

▸ **findStashAlbumPaths**(`album`): `PathTuple`

Creates a path tuple containing the full path to the stashed album

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `album` | [`Album`](../wiki/lib.photos-library.model.album.Album) | The album within the stash |

#### Returns

`PathTuple`

A PathTuple containing the name based and UUID based path (not validated)

#### Defined in

[lib/photos-library/photos-library.ts:309](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L309)

___

### getFullPathAndCreate

▸ **getFullPathAndCreate**(`subpaths`): `string`

Joins the subpaths & photosDataDir together and creates the folder recursively if it does not exist

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `subpaths` | `string`[] | An array of subpaths |

#### Returns

`string`

The full path

#### Defined in

[lib/photos-library/photos-library.ts:60](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L60)

___

### linkAlbumAssets

▸ **linkAlbumAssets**(`album`, `albumPath`): `void`

Links the assets for the given album

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `album` | [`Album`](../wiki/lib.photos-library.model.album.Album) | Album holding information about the linked assets |
| `albumPath` | `string` | Album path to link assets to iCPSEventRuntimeWarning.LINK_ERROR - If linking of an asset fails |

#### Returns

`void`

**`Remarks`**

ALbums only refer to PrimaryAssets - hardcoding this

#### Defined in

[lib/photos-library/photos-library.ts:400](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L400)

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

[lib/photos-library/photos-library.ts:134](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L134)

___

### loadAlbums

▸ **loadAlbums**(): `Promise`<[`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>\>

Recursively loads all albums from disk

#### Returns

`Promise`<[`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Album`](../wiki/lib.photos-library.model.album.Album)\>\>

A structured list of albums, as they are currently present on disk

#### Defined in

[lib/photos-library/photos-library.ts:119](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L119)

___

### loadAssets

▸ **loadAssets**(): `Promise`<[`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\>\>

Loads all assets from disk

#### Returns

`Promise`<[`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\>\>

A structured list of assets, as they are currently present on disk

#### Defined in

[lib/photos-library/photos-library.ts:74](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L74)

___

### loadAssetsForZone

▸ **loadAssetsForZone**(`zone`): `Promise`<[`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\>\>

Loads all assets from disk for a given zone

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `zone` | [`Zones`](../wiki/lib.icloud.icloud-photos.query-builder.Zones) | Either 'primary' or 'shared' |

#### Returns

`Promise`<[`PLibraryEntities`](../wiki/lib.photos-library.model.photos-entity#plibraryentities)<[`Asset`](../wiki/lib.photos-library.model.asset.Asset)\>\>

A structured list of assets, as they are currently present on disk
 iCPSEventRuntimeWarning.FILETYPE_ERROR - If a file with an unknown extension is found
 iCPSEventRuntimeWarning.LIBRARY_LOAD_ERROR - If any other error occurs while loading an asset

#### Defined in

[lib/photos-library/photos-library.ts:88](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L88)

___

### movePathTuple

▸ **movePathTuple**(`src`, `dest`): `void`

Moves & re-links the path tuple - if named path cannot be found, unlinking will be ignored
Modified time is applied to target's modified and access time (atime is not reliable)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `src` | `PathTuple` | The source of folders |
| `dest` | `PathTuple` | The destination of folders |

#### Returns

`void`

**`Throws`**

An iCPSError, if the source paths cannot be found or destination paths already exist

#### Defined in

[lib/photos-library/photos-library.ts:491](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L491)

___

### readAlbumTypeFromPath

▸ **readAlbumTypeFromPath**(`thisPath`): `Promise`<[`AlbumType`](../wiki/lib.photos-library.model.album.AlbumType)\>

Derives the album type of a given folder, based on its content

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `thisPath` | `string` | The path to the folder on disk |

#### Returns

`Promise`<[`AlbumType`](../wiki/lib.photos-library.model.album.AlbumType)\>

The album type of the folder
 iCPSEventRuntimeWarning.EXTRANEOUS_FILE - If an album contains extraneous files (instead of only symlinks)

#### Defined in

[lib/photos-library/photos-library.ts:224](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L224)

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

[lib/photos-library/photos-library.ts:209](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L209)

___

### removeDeadSymlink

▸ **removeDeadSymlink**(`symlinkPath`, `cause?`): `Promise`<`void`\>

Will try and remove a dead symlink

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `symlinkPath` | `string` | Location of the potential dead symlink |
| `cause?` | `Error` | Optional cause of the execution of this function |

#### Returns

`Promise`<`void`\>

**`Throws`**

An iCPSError in case the provided path is NOT a dead symlink

#### Defined in

[lib/photos-library/photos-library.ts:185](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L185)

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

[lib/photos-library/photos-library.ts:476](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L476)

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

[lib/photos-library/photos-library.ts:464](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L464)

___

### verifyAsset

▸ **verifyAsset**(`asset`): `Promise`<`boolean`\>

Verifies if a given Asset object is present on disk

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `asset` | [`Asset`](../wiki/lib.photos-library.model.asset.Asset) | The asset to verify |

#### Returns

`Promise`<`boolean`\>

True, if the Asset object is present on disk

**`Throws`**

An error, in case the object cannot be verified

#### Defined in

[lib/photos-library/photos-library.ts:271](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L271)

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

**`Throws`**

An iCPSError, if any album related directories already exist

#### Defined in

[lib/photos-library/photos-library.ts:365](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/photos-library.ts#L365)
