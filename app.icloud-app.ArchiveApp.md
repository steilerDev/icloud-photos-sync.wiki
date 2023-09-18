# Class: ArchiveApp

[app/icloud-app](../wiki/app.icloud-app).ArchiveApp

This application will first perform a synchronization and then archive a given local path

## Hierarchy

- [`SyncApp`](../wiki/app.icloud-app.SyncApp)

  ↳ **`ArchiveApp`**

## Table of contents

### Constructors

- [constructor](../wiki/app.icloud-app.ArchiveApp#constructor)

### Properties

- [archiveEngine](../wiki/app.icloud-app.ArchiveApp#archiveengine)
- [archivePath](../wiki/app.icloud-app.ArchiveApp#archivepath)
- [icloud](../wiki/app.icloud-app.ArchiveApp#icloud)
- [photosLibrary](../wiki/app.icloud-app.ArchiveApp#photoslibrary)
- [syncEngine](../wiki/app.icloud-app.ArchiveApp#syncengine)

### Methods

- [acquireLibraryLock](../wiki/app.icloud-app.ArchiveApp#acquirelibrarylock)
- [clean](../wiki/app.icloud-app.ArchiveApp#clean)
- [releaseLibraryLock](../wiki/app.icloud-app.ArchiveApp#releaselibrarylock)
- [run](../wiki/app.icloud-app.ArchiveApp#run)

## Constructors

### constructor

• **new ArchiveApp**(`archivePath`)

Creates and sets up the necessary infrastructure for this app

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `archivePath` | `string` | The path to the folder that should get archived |

#### Overrides

[SyncApp](../wiki/app.icloud-app.SyncApp).[constructor](../wiki/app.icloud-app.SyncApp#constructor)

#### Defined in

[app/icloud-app.ts:277](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/icloud-app.ts#L277)

## Properties

### archiveEngine

• **archiveEngine**: [`ArchiveEngine`](../wiki/lib.archive-engine.archive-engine.ArchiveEngine)

This sessions' Archive Engine object

#### Defined in

[app/icloud-app.ts:266](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/icloud-app.ts#L266)

___

### archivePath

• **archivePath**: `string`

The local path to be archived

#### Defined in

[app/icloud-app.ts:271](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/icloud-app.ts#L271)

___

### icloud

• **icloud**: [`iCloud`](../wiki/lib.icloud.icloud.iCloud)

This sessions' iCloud object

#### Inherited from

[SyncApp](../wiki/app.icloud-app.SyncApp).[icloud](../wiki/app.icloud-app.SyncApp#icloud)

#### Defined in

[app/icloud-app.ts:76](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/icloud-app.ts#L76)

___

### photosLibrary

• **photosLibrary**: [`PhotosLibrary`](../wiki/lib.photos-library.photos-library.PhotosLibrary)

This sessions' Photos Library object

#### Inherited from

[SyncApp](../wiki/app.icloud-app.SyncApp).[photosLibrary](../wiki/app.icloud-app.SyncApp#photoslibrary)

#### Defined in

[app/icloud-app.ts:211](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/icloud-app.ts#L211)

___

### syncEngine

• **syncEngine**: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine)

This sessions' Sync Engine object

#### Inherited from

[SyncApp](../wiki/app.icloud-app.SyncApp).[syncEngine](../wiki/app.icloud-app.SyncApp#syncengine)

#### Defined in

[app/icloud-app.ts:216](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/icloud-app.ts#L216)

## Methods

### acquireLibraryLock

▸ **acquireLibraryLock**(): `Promise`<`void`\>

Tries to acquire the lock for the local library to execute a sync

#### Returns

`Promise`<`void`\>

**`Throws`**

An iCPSError, if the lock could not be acquired

#### Inherited from

[SyncApp](../wiki/app.icloud-app.SyncApp).[acquireLibraryLock](../wiki/app.icloud-app.SyncApp#acquirelibrarylock)

#### Defined in

[app/icloud-app.ts:128](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/icloud-app.ts#L128)

___

### clean

▸ **clean**(): `Promise`<`void`\>

Removes all established event listeners and releases the library lock

#### Returns

`Promise`<`void`\>

#### Overrides

[SyncApp](../wiki/app.icloud-app.SyncApp).[clean](../wiki/app.icloud-app.SyncApp#clean)

#### Defined in

[app/icloud-app.ts:306](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/icloud-app.ts#L306)

___

### releaseLibraryLock

▸ **releaseLibraryLock**(): `Promise`<`void`\>

Tries to release the lock for the local library after completing a sync

#### Returns

`Promise`<`void`\>

**`Throws`**

An iCPSError, if the lock could not be released

#### Inherited from

[SyncApp](../wiki/app.icloud-app.SyncApp).[releaseLibraryLock](../wiki/app.icloud-app.SyncApp#releaselibrarylock)

#### Defined in

[app/icloud-app.ts:147](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/icloud-app.ts#L147)

___

### run

▸ **run**(): `Promise`<`unknown`\>

This function will first perform a synchronization run and then attempt to archive the provided path

#### Returns

`Promise`<`unknown`\>

A promise that resolves once the operation has finished

**`Throws`**

An ArchiveError in case an error occurs

#### Overrides

[SyncApp](../wiki/app.icloud-app.SyncApp).[run](../wiki/app.icloud-app.SyncApp#run)

#### Defined in

[app/icloud-app.ts:288](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/icloud-app.ts#L288)
