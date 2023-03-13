# Class: TokenApp

[app/icloud-app](../wiki/app.icloud-app).TokenApp

This application will print the locally stored token, acquire a new one (if necessary) and print it to the CLI

## Hierarchy

- [`iCloudApp`](../wiki/app.icloud-app.iCloudApp)

  ↳ **`TokenApp`**

## Table of contents

### Constructors

- [constructor](../wiki/app.icloud-app.TokenApp#constructor)

### Properties

- [icloud](../wiki/app.icloud-app.TokenApp#icloud)
- [options](../wiki/app.icloud-app.TokenApp#options)

### Methods

- [acquireLibraryLock](../wiki/app.icloud-app.TokenApp#acquirelibrarylock)
- [clean](../wiki/app.icloud-app.TokenApp#clean)
- [releaseLibraryLock](../wiki/app.icloud-app.TokenApp#releaselibrarylock)
- [run](../wiki/app.icloud-app.TokenApp#run)

## Constructors

### constructor

• **new TokenApp**(`options`)

Creates and sets up the necessary infrastructure

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | [`iCPSAppOptions`](../wiki/app.factory#icpsappoptions) | The parsed CLI options |

#### Inherited from

[iCloudApp](../wiki/app.icloud-app.iCloudApp).[constructor](../wiki/app.icloud-app.iCloudApp#constructor)

#### Defined in

[src/app/icloud-app.ts:116](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L116)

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

#### Inherited from

[iCloudApp](../wiki/app.icloud-app.iCloudApp).[clean](../wiki/app.icloud-app.iCloudApp#clean)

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

#### Inherited from

[iCloudApp](../wiki/app.icloud-app.iCloudApp).[releaseLibraryLock](../wiki/app.icloud-app.iCloudApp#releaselibrarylock)

#### Defined in

[src/app/icloud-app.ts:184](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L184)

___

### run

▸ **run**(`...eventHandlers`): `Promise`<`unknown`\>

This function will validate the currently stored account token and print it afterwards

**`Throws`**

A TokenError in case an error occurs

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...eventHandlers` | [`EventHandler`](../wiki/app.event.event-handler.EventHandler)[] | A list of EventHandlers that will be registering relevant objects |

#### Returns

`Promise`<`unknown`\>

A promise that resolves once the operation has been completed

#### Overrides

[iCloudApp](../wiki/app.icloud-app.iCloudApp).[run](../wiki/app.icloud-app.iCloudApp#run)

#### Defined in

[src/app/icloud-app.ts:210](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L210)
