# Class: SyncApp

[app/icloud-app](../wiki/app.icloud-app).SyncApp

This application will perform a synchronization of the provided Photos Library using the authenticated iCloud connection

## Hierarchy

- `iCloudApp`

  ↳ **`SyncApp`**

  ↳↳ [`ArchiveApp`](../wiki/app.icloud-app.ArchiveApp)

## Table of contents

### Constructors

- [constructor](../wiki/app.icloud-app.SyncApp#constructor)

### Properties

- [icloud](../wiki/app.icloud-app.SyncApp#icloud)
- [photosLibrary](../wiki/app.icloud-app.SyncApp#photoslibrary)
- [syncEngine](../wiki/app.icloud-app.SyncApp#syncengine)

### Methods

- [acquireLibraryLock](../wiki/app.icloud-app.SyncApp#acquirelibrarylock)
- [clean](../wiki/app.icloud-app.SyncApp#clean)
- [releaseLibraryLock](../wiki/app.icloud-app.SyncApp#releaselibrarylock)
- [run](../wiki/app.icloud-app.SyncApp#run)

## Constructors

### constructor

• **new SyncApp**()

Creates and sets up the necessary infrastructure for this app

#### Overrides

iCloudApp.constructor

#### Defined in

[app/icloud-app.ts:221](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/icloud-app.ts#L221)

## Properties

### icloud

• **icloud**: [`iCloud`](../wiki/lib.icloud.icloud.iCloud)

This sessions' iCloud object

#### Inherited from

iCloudApp.icloud

#### Defined in

[app/icloud-app.ts:76](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/icloud-app.ts#L76)

___

### photosLibrary

• **photosLibrary**: [`PhotosLibrary`](../wiki/lib.photos-library.photos-library.PhotosLibrary)

This sessions' Photos Library object

#### Defined in

[app/icloud-app.ts:211](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/icloud-app.ts#L211)

___

### syncEngine

• **syncEngine**: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine)

This sessions' Sync Engine object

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

iCloudApp.acquireLibraryLock

#### Defined in

[app/icloud-app.ts:128](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/icloud-app.ts#L128)

___

### clean

▸ **clean**(): `Promise`<`void`\>

Removes all established event listeners and releases the library lock

#### Returns

`Promise`<`void`\>

#### Overrides

iCloudApp.clean

#### Defined in

[app/icloud-app.ts:254](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/icloud-app.ts#L254)

___

### releaseLibraryLock

▸ **releaseLibraryLock**(): `Promise`<`void`\>

Tries to release the lock for the local library after completing a sync

#### Returns

`Promise`<`void`\>

**`Throws`**

An iCPSError, if the lock could not be released

#### Inherited from

iCloudApp.releaseLibraryLock

#### Defined in

[app/icloud-app.ts:147](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/icloud-app.ts#L147)

___

### run

▸ **run**(): `Promise`<`unknown`\>

Runs the synchronization of the local Photo Library

#### Returns

`Promise`<`unknown`\>

A Promise that resolves to a tuple containing containing the list of assets and albums as fetched from the remote state. The returned arrays might be empty, if the iCloud connection was not established successfully.

**`Throws`**

An iCPSError in case an error occurs

#### Overrides

iCloudApp.run

#### Defined in

[app/icloud-app.ts:232](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/icloud-app.ts#L232)
