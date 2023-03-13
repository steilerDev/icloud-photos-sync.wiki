# Class: iCloudApp

[app/icloud-app](../wiki/app.icloud-app).iCloudApp

This is the base application class which will setup and manage the iCloud connection and local Photos Library

## Hierarchy

- [`iCPSApp`](../wiki/app.icloud-app.iCPSApp)

  ↳ **`iCloudApp`**

  ↳↳ [`TokenApp`](../wiki/app.icloud-app.TokenApp)

  ↳↳ [`SyncApp`](../wiki/app.icloud-app.SyncApp)

## Table of contents

### Constructors

- [constructor](../wiki/app.icloud-app.iCloudApp#constructor)

### Properties

- [icloud](../wiki/app.icloud-app.iCloudApp#icloud)
- [options](../wiki/app.icloud-app.iCloudApp#options)

### Methods

- [acquireLibraryLock](../wiki/app.icloud-app.iCloudApp#acquirelibrarylock)
- [clean](../wiki/app.icloud-app.iCloudApp#clean)
- [releaseLibraryLock](../wiki/app.icloud-app.iCloudApp#releaselibrarylock)
- [run](../wiki/app.icloud-app.iCloudApp#run)

## Constructors

### constructor

• **new iCloudApp**(`options`)

Creates and sets up the necessary infrastructure

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | [`iCPSAppOptions`](../wiki/app.factory#icpsappoptions) | The parsed CLI options |

#### Overrides

[iCPSApp](../wiki/app.icloud-app.iCPSApp).[constructor](../wiki/app.icloud-app.iCPSApp#constructor)

#### Defined in

[src/app/icloud-app.ts:116](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L116)

## Properties

### icloud

• **icloud**: [`iCloud`](../wiki/lib.icloud.icloud.iCloud)

This sessions' iCloud object

#### Defined in

[src/app/icloud-app.ts:110](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L110)

___

### options

• **options**: [`iCPSAppOptions`](../wiki/app.factory#icpsappoptions)

#### Inherited from

[iCPSApp](../wiki/app.icloud-app.iCPSApp).[options](../wiki/app.icloud-app.iCPSApp#options)

#### Defined in

[src/app/icloud-app.ts:25](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L25)

## Methods

### acquireLibraryLock

▸ **acquireLibraryLock**(): `Promise`<`void`\>

Tries to acquire the lock for the local library to execute a sync

**`Throws`**

A Library Error, if the lock could not be acquired

#### Returns

`Promise`<`void`\>

#### Defined in

[src/app/icloud-app.ts:165](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L165)

___

### clean

▸ **clean**(): `Promise`<`void`\>

Removes all established event listeners and releases the library lock

#### Returns

`Promise`<`void`\>

#### Defined in

[src/app/icloud-app.ts:156](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L156)

___

### releaseLibraryLock

▸ **releaseLibraryLock**(): `Promise`<`void`\>

Tries to release the lock for the local library after completing a sync

**`Throws`**

A Library Error, if the lock could not be released

#### Returns

`Promise`<`void`\>

#### Defined in

[src/app/icloud-app.ts:184](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L184)

___

### run

▸ **run**(`...eventHandlers`): `Promise`<`unknown`\>

This function acquires the library lock and establishes the iCloud connection.

**`Throws`**

A iCPSError in case an error occurs

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...eventHandlers` | [`EventHandler`](../wiki/app.event.event-handler.EventHandler)[] | A list of EventHandlers that will be registering relevant objects |

#### Returns

`Promise`<`unknown`\>

A promise that resolves once the iCloud service is fully available

#### Overrides

[iCPSApp](../wiki/app.icloud-app.iCPSApp).[run](../wiki/app.icloud-app.iCPSApp#run)

#### Defined in

[src/app/icloud-app.ts:134](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L134)
