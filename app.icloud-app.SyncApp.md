# Class: SyncApp

[app/icloud-app](../wiki/app.icloud-app).SyncApp

This application will perform a synchronization of the provided Photos Library using the authenticated iCloud connection

## Hierarchy

- [`iCloudApp`](../wiki/app.icloud-app.iCloudApp)

  ↳ **`SyncApp`**

  ↳↳ [`ArchiveApp`](../wiki/app.icloud-app.ArchiveApp)

## Table of contents

### Constructors

- [constructor](../wiki/app.icloud-app.SyncApp#constructor)

### Properties

- [icloud](../wiki/app.icloud-app.SyncApp#icloud)
- [options](../wiki/app.icloud-app.SyncApp#options)
- [photosLibrary](../wiki/app.icloud-app.SyncApp#photoslibrary)
- [syncEngine](../wiki/app.icloud-app.SyncApp#syncengine)

### Methods

- [acquireLibraryLock](../wiki/app.icloud-app.SyncApp#acquirelibrarylock)
- [clean](../wiki/app.icloud-app.SyncApp#clean)
- [releaseLibraryLock](../wiki/app.icloud-app.SyncApp#releaselibrarylock)
- [run](../wiki/app.icloud-app.SyncApp#run)

## Constructors

### constructor

• **new SyncApp**(`options`)

Creates and sets up the necessary infrastructure for this app

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | [`iCPSAppOptions`](../wiki/app.factory#icpsappoptions) | The parsed CLI options |

#### Overrides

[iCloudApp](../wiki/app.icloud-app.iCloudApp).[constructor](../wiki/app.icloud-app.iCloudApp#constructor)

#### Defined in

[src/app/icloud-app.ts:246](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L246)

## Properties

### icloud

• **icloud**: [`iCloud`](../wiki/lib.icloud.icloud.iCloud)

This sessions' iCloud object

#### Inherited from

[iCloudApp](../wiki/app.icloud-app.iCloudApp).[icloud](../wiki/app.icloud-app.iCloudApp#icloud)

#### Defined in

[src/app/icloud-app.ts:110](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L110)

___

### options

• **options**: [`iCPSAppOptions`](../wiki/app.factory#icpsappoptions)

#### Inherited from

[iCloudApp](../wiki/app.icloud-app.iCloudApp).[options](../wiki/app.icloud-app.iCloudApp#options)

#### Defined in

[src/app/icloud-app.ts:25](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L25)

___

### photosLibrary

• **photosLibrary**: [`PhotosLibrary`](../wiki/lib.photos-library.photos-library.PhotosLibrary)

This sessions' Photos Library object

#### Defined in

[src/app/icloud-app.ts:235](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L235)

___

### syncEngine

• **syncEngine**: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine)

This sessions' Sync Engine object

#### Defined in

[src/app/icloud-app.ts:240](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L240)

## Methods

### acquireLibraryLock

▸ **acquireLibraryLock**(): `Promise`<`void`\>

Tries to acquire the lock for the local library to execute a sync

**`Throws`**

A Library Error, if the lock could not be acquired

#### Returns

`Promise`<`void`\>

#### Inherited from

[iCloudApp](../wiki/app.icloud-app.iCloudApp).[acquireLibraryLock](../wiki/app.icloud-app.iCloudApp#acquirelibrarylock)

#### Defined in

[src/app/icloud-app.ts:165](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L165)

___

### clean

▸ **clean**(): `Promise`<`void`\>

Removes all established event listeners and releases the library lock

#### Returns

`Promise`<`void`\>

#### Overrides

[iCloudApp](../wiki/app.icloud-app.iCloudApp).[clean](../wiki/app.icloud-app.iCloudApp#clean)

#### Defined in

[src/app/icloud-app.ts:277](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L277)

___

### releaseLibraryLock

▸ **releaseLibraryLock**(): `Promise`<`void`\>

Tries to release the lock for the local library after completing a sync

**`Throws`**

A Library Error, if the lock could not be released

#### Returns

`Promise`<`void`\>

#### Inherited from

[iCloudApp](../wiki/app.icloud-app.iCloudApp).[releaseLibraryLock](../wiki/app.icloud-app.iCloudApp#releaselibrarylock)

#### Defined in

[src/app/icloud-app.ts:184](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L184)

___

### run

▸ **run**(`...eventHandlers`): `Promise`<`unknown`\>

Runs the synchronization of the local Photo Library

**`Throws`**

A SyncError in case an error occurs

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...eventHandlers` | [`EventHandler`](../wiki/app.event.event-handler.EventHandler)[] | A list of EventHandlers that will be registering relevant objects |

#### Returns

`Promise`<`unknown`\>

A Promise that resolves to a tuple containing a list of assets as fetched from the remote state. It can be assumed that this reflects the local state (given a warning free execution of the sync).

#### Overrides

[iCloudApp](../wiki/app.icloud-app.iCloudApp).[run](../wiki/app.icloud-app.iCloudApp#run)

#### Defined in

[src/app/icloud-app.ts:258](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L258)
