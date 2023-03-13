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

- [event](../wiki/app.icloud-app.DaemonApp#event)
- [job](../wiki/app.icloud-app.DaemonApp#job)
- [options](../wiki/app.icloud-app.DaemonApp#options)

### Methods

- [performScheduledSync](../wiki/app.icloud-app.DaemonApp#performscheduledsync)
- [run](../wiki/app.icloud-app.DaemonApp#run)

## Constructors

### constructor

• **new DaemonApp**(`options`)

Builds the app

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | [`iCPSAppOptions`](../wiki/app.factory#icpsappoptions) | CLI Options for the app |

#### Overrides

[iCPSApp](../wiki/app.icloud-app.iCPSApp).[constructor](../wiki/app.icloud-app.iCPSApp#constructor)

#### Defined in

[src/app/icloud-app.ts:67](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L67)

## Properties

### event

• **event**: [`DaemonAppEvents`](../wiki/app.icloud-app.DaemonAppEvents)

EventEmitter to notify EventHandlers

#### Defined in

[src/app/icloud-app.ts:61](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L61)

___

### job

• `Optional` **job**: `Cron`

Holds the cron job

#### Defined in

[src/app/icloud-app.ts:56](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L56)

___

### options

• **options**: [`iCPSAppOptions`](../wiki/app.factory#icpsappoptions)

#### Inherited from

[iCPSApp](../wiki/app.icloud-app.iCPSApp).[options](../wiki/app.icloud-app.iCPSApp#options)

#### Defined in

[src/app/icloud-app.ts:25](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L25)

## Methods

### performScheduledSync

▸ **performScheduledSync**(`eventHandlers`, `syncApp?`): `Promise`<`void`\>

Perform a scheduled sync using the provided event handlers

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventHandlers` | [`EventHandler`](../wiki/app.event.event-handler.EventHandler)[] | Event handlers of daemon app |
| `syncApp` | [`SyncApp`](../wiki/app.icloud-app.SyncApp) | Parametrized for testability - will be freshly initiated if omitted |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/app/icloud-app.ts:89](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L89)

___

### run

▸ **run**(`...eventHandlers`): `Promise`<`void`\>

Schedule the synchronization based on the provided cron string

#### Parameters

| Name | Type |
| :------ | :------ |
| `...eventHandlers` | [`EventHandler`](../wiki/app.event.event-handler.EventHandler)[] |

#### Returns

`Promise`<`void`\>

Once the job has been scheduled

#### Overrides

[iCPSApp](../wiki/app.icloud-app.iCPSApp).[run](../wiki/app.icloud-app.iCPSApp#run)

#### Defined in

[src/app/icloud-app.ts:76](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L76)
