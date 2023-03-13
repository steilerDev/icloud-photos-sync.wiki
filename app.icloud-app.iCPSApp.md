# Class: iCPSApp

[app/icloud-app](../wiki/app.icloud-app).iCPSApp

## Hierarchy

- **`iCPSApp`**

  ↳ [`DaemonApp`](../wiki/app.icloud-app.DaemonApp)

  ↳ [`iCloudApp`](../wiki/app.icloud-app.iCloudApp)

## Table of contents

### Constructors

- [constructor](../wiki/app.icloud-app.iCPSApp#constructor)

### Properties

- [options](../wiki/app.icloud-app.iCPSApp#options)

### Methods

- [run](../wiki/app.icloud-app.iCPSApp#run)

## Constructors

### constructor

• **new iCPSApp**(`options`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`iCPSAppOptions`](../wiki/app.factory#icpsappoptions) |

#### Defined in

[src/app/icloud-app.ts:27](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L27)

## Properties

### options

• **options**: [`iCPSAppOptions`](../wiki/app.factory#icpsappoptions)

#### Defined in

[src/app/icloud-app.ts:25](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L25)

## Methods

### run

▸ `Abstract` **run**(`...eventHandlers`): `Promise`<`unknown`\>

Executes this app

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...eventHandlers` | [`EventHandler`](../wiki/app.event.event-handler.EventHandler)[] | A list of EventHandlers that will be registering relevant objects |

#### Returns

`Promise`<`unknown`\>

#### Defined in

[src/app/icloud-app.ts:37](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/icloud-app.ts#L37)
