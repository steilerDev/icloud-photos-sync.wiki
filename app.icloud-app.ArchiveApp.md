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
- [options](../wiki/app.icloud-app.ArchiveApp#options)
- [photosLibrary](../wiki/app.icloud-app.ArchiveApp#photoslibrary)
- [syncEngine](../wiki/app.icloud-app.ArchiveApp#syncengine)

### Methods

- [acquireLibraryLock](../wiki/app.icloud-app.ArchiveApp#acquirelibrarylock)
- [clean](../wiki/app.icloud-app.ArchiveApp#clean)
- [releaseLibraryLock](../wiki/app.icloud-app.ArchiveApp#releaselibrarylock)
- [run](../wiki/app.icloud-app.ArchiveApp#run)

## Constructors

### constructor

• **new ArchiveApp**(`options`, `archivePath`)

Creates and sets up the necessary infrastructure for this app

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | [`iCPSAppOptions`](../wiki/app.factory#icpsappoptions) | The parsed CLI options |
| `archivePath` | `string` | The path to the folder that should get archived |

#### Overrides

[SyncApp](../wiki/app.icloud-app.SyncApp).[constructor](../wiki/app.icloud-app.SyncApp#constructor)

#### Defined in

[src/app/icloud-app.ts:302](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L302)

## Properties

### archiveEngine

• **archiveEngine**: [`ArchiveEngine`](../wiki/lib.archive-engine.archive-engine.ArchiveEngine)

This sessions' Archive Engine object

#### Defined in

[src/app/icloud-app.ts:290](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L290)

___

### archivePath

• **archivePath**: `string`

The local path to be archived

#### Defined in

[src/app/icloud-app.ts:295](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L295)

___

### icloud

• **icloud**: [`iCloud`](../wiki/lib.icloud.icloud.iCloud)

This sessions' iCloud object

#### Inherited from

[SyncApp](../wiki/app.icloud-app.SyncApp).[icloud](../wiki/app.icloud-app.SyncApp#icloud)

#### Defined in

[src/app/icloud-app.ts:110](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L110)

___

### options

• **options**: [`iCPSAppOptions`](../wiki/app.factory#icpsappoptions)

#### Inherited from

[SyncApp](../wiki/app.icloud-app.SyncApp).[options](../wiki/app.icloud-app.SyncApp#options)

#### Defined in

[src/app/icloud-app.ts:25](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L25)

___

### photosLibrary

• **photosLibrary**: [`PhotosLibrary`](../wiki/lib.photos-library.photos-library.PhotosLibrary)

This sessions' Photos Library object

#### Inherited from

[SyncApp](../wiki/app.icloud-app.SyncApp).[photosLibrary](../wiki/app.icloud-app.SyncApp#photoslibrary)

#### Defined in

[src/app/icloud-app.ts:235](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L235)

___

### syncEngine

• **syncEngine**: [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine)

This sessions' Sync Engine object

#### Inherited from

[SyncApp](../wiki/app.icloud-app.SyncApp).[syncEngine](../wiki/app.icloud-app.SyncApp#syncengine)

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

[SyncApp](../wiki/app.icloud-app.SyncApp).[acquireLibraryLock](../wiki/app.icloud-app.SyncApp#acquirelibrarylock)

#### Defined in

[src/app/icloud-app.ts:165](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L165)

___

### clean

▸ **clean**(): `Promise`<`void`\>

Removes all established event listeners and releases the library lock

#### Returns

`Promise`<`void`\>

#### Overrides

[SyncApp](../wiki/app.icloud-app.SyncApp).[clean](../wiki/app.icloud-app.SyncApp#clean)

#### Defined in

[src/app/icloud-app.ts:334](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L334)

___

### releaseLibraryLock

▸ **releaseLibraryLock**(): `Promise`<`void`\>

Tries to release the lock for the local library after completing a sync

**`Throws`**

A Library Error, if the lock could not be released

#### Returns

`Promise`<`void`\>

#### Inherited from

[SyncApp](../wiki/app.icloud-app.SyncApp).[releaseLibraryLock](../wiki/app.icloud-app.SyncApp#releaselibrarylock)

#### Defined in

[src/app/icloud-app.ts:184](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L184)

___

### run

▸ **run**(`...eventHandlers`): `Promise`<`unknown`\>

This function will first perform a synchronization run and then attempt to archive the provided path

**`Throws`**

An ArchiveError in case an error occurs

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...eventHandlers` | [`EventHandler`](../wiki/app.event.event-handler.EventHandler)[] | A list of EventHandlers that will be registering relevant objects |

#### Returns

`Promise`<`unknown`\>

A promise that resolves once the operation has finished

#### Overrides

[SyncApp](../wiki/app.icloud-app.SyncApp).[run](../wiki/app.icloud-app.SyncApp#run)

#### Defined in

[src/app/icloud-app.ts:314](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L314)
