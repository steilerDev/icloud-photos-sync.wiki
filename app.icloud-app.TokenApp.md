# Class: TokenApp

[app/icloud-app](../wiki/app.icloud-app).TokenApp

This application will print the locally stored token, acquire a new one (if necessary) and print it to the CLI

## Hierarchy

- `iCloudApp`

  ↳ **`TokenApp`**

## Table of contents

### Constructors

- [constructor](../wiki/app.icloud-app.TokenApp#constructor)

### Properties

- [icloud](../wiki/app.icloud-app.TokenApp#icloud)

### Methods

- [acquireLibraryLock](../wiki/app.icloud-app.TokenApp#acquirelibrarylock)
- [clean](../wiki/app.icloud-app.TokenApp#clean)
- [releaseLibraryLock](../wiki/app.icloud-app.TokenApp#releaselibrarylock)
- [run](../wiki/app.icloud-app.TokenApp#run)

## Constructors

### constructor

• **new TokenApp**()

Creates and sets up the necessary infrastructure

#### Inherited from

iCloudApp.constructor

#### Defined in

[app/icloud-app.ts:75](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/icloud-app.ts#L75)

## Properties

### icloud

• **icloud**: [`iCloud`](../wiki/lib.icloud.icloud.iCloud)

This sessions' iCloud object

#### Inherited from

iCloudApp.icloud

#### Defined in

[app/icloud-app.ts:70](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/icloud-app.ts#L70)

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

[app/icloud-app.ts:122](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/icloud-app.ts#L122)

___

### clean

▸ **clean**(): `Promise`<`void`\>

Removes all established event listeners and releases the library lock

#### Returns

`Promise`<`void`\>

#### Overrides

iCloudApp.clean

#### Defined in

[app/icloud-app.ts:200](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/icloud-app.ts#L200)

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

[app/icloud-app.ts:145](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/icloud-app.ts#L145)

___

### run

▸ **run**(): `Promise`<`unknown`\>

This function will validate the currently stored account token and print it afterwards

#### Returns

`Promise`<`unknown`\>

A promise that resolves once the operation has been completed

**`Throws`**

An iCPSError in case an error occurs
 iCPSEventPhotos.READY - Once the token has been validated in order for the Promise to resolve
 iCPSEventApp.TOKEN - Once the token has been validated in order for the CLI to print it

#### Overrides

iCloudApp.run

#### Defined in

[app/icloud-app.ts:176](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/icloud-app.ts#L176)
