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
| `options` | `OptionValues` |

#### Defined in

[src/app/icloud-app.ts:26](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/app/icloud-app.ts#L26)

## Properties

### options

• **options**: `OptionValues`

#### Defined in

[src/app/icloud-app.ts:24](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/app/icloud-app.ts#L24)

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

[src/app/icloud-app.ts:36](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/app/icloud-app.ts#L36)
