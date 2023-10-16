# Class: DaemonApp

[app/icloud-app](../wiki/app.icloud-app).DaemonApp

This app will allow running in scheduled daemon mode - where a sync is executed based on a cron schedule

## Hierarchy

- [`iCPSApp`](../wiki/app.icloud-app.iCPSApp)

  ↳ **`DaemonApp`**

## Table of contents

### Constructors

- [constructor](../wiki/app.icloud-app.DaemonApp#constructor)

### Properties

- [job](../wiki/app.icloud-app.DaemonApp#job)

### Methods

- [performScheduledSync](../wiki/app.icloud-app.DaemonApp#performscheduledsync)
- [run](../wiki/app.icloud-app.DaemonApp#run)

## Constructors

### constructor

• **new DaemonApp**()

#### Inherited from

[iCPSApp](../wiki/app.icloud-app.iCPSApp).[constructor](../wiki/app.icloud-app.iCPSApp#constructor)

## Properties

### job

• **job**: `Cron`

Holds the cron job

#### Defined in

[app/icloud-app.ts:31](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/icloud-app.ts#L31)

## Methods

### performScheduledSync

▸ **performScheduledSync**(`syncApp?`): `Promise`<`void`\>

Perform a scheduled sync

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `syncApp` | [`SyncApp`](../wiki/app.icloud-app.SyncApp) | Parametrized for testability - will be freshly initiated if omitted |

#### Returns

`Promise`<`void`\>

#### Defined in

[app/icloud-app.ts:48](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/icloud-app.ts#L48)

___

### run

▸ **run**(): `Promise`<`void`\>

Schedule the synchronization based on the provided cron string

#### Returns

`Promise`<`void`\>

Once the job has been scheduled

#### Overrides

[iCPSApp](../wiki/app.icloud-app.iCPSApp).[run](../wiki/app.icloud-app.iCPSApp#run)

#### Defined in

[app/icloud-app.ts:37](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/icloud-app.ts#L37)
