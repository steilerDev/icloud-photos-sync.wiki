# Module: app/factory

## Table of contents

### Type Aliases

- [iCPSAppOptions](../wiki/app.factory#icpsappoptions)

### Functions

- [appFactory](../wiki/app.factory#appfactory)
- [argParser](../wiki/app.factory#argparser)

## Type Aliases

### iCPSAppOptions

Ƭ **iCPSAppOptions**: `Object`

Typed available app options

#### Type declaration

| Name | Type |
| :------ | :------ |
| `dataDir` | `string` |
| `downloadThreads` | `number` |
| `downloadTimeout` | `number` |
| `enableCrashReporting` | `boolean` |
| `enableNetworkCapture` | `boolean` |
| `exportMetrics` | `boolean` |
| `failOnMfa` | `boolean` |
| `force` | `boolean` |
| `logLevel` | [`LogLevel`](../wiki/app.event.log.LogLevel) |
| `logToCli` | `boolean` |
| `maxRetries` | `number` |
| `metadataRate` | [`number`, `number`] |
| `password` | `string` |
| `port` | `number` |
| `refreshToken` | `boolean` |
| `remoteDelete` | `boolean` |
| `schedule` | `string` |
| `silent` | `boolean` |
| `suppressWarnings` | `boolean` |
| `trustToken?` | `string` |
| `username` | `string` |

#### Defined in

[app/factory.ts:87](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/factory.ts#L87)

## Functions

### appFactory

▸ **appFactory**(`argv`): `Promise`<[`iCPSApp`](../wiki/app.icloud-app.iCPSApp)\>

This function will parse the provided string array and environment variables and return the correct application object.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `argv` | `string`[] | The argument vector to be parsed |

#### Returns

`Promise`<[`iCPSApp`](../wiki/app.icloud-app.iCPSApp)\>

- A promise that resolves to the correct application object. Once the promise resolves, the global resource singleton will also be available. If the program is not able to parse the options, or required options are missing, an error message is printed to stderr and the promise rejects with a CommanderError.

#### Defined in

[app/factory.ts:233](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/factory.ts#L233)

___

### argParser

▸ **argParser**(`callback`): `Command`

Creates the argument parser for the CLI and environment variables

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callback` | (`res`: [`iCPSApp`](../wiki/app.icloud-app.iCPSApp)) => `void` | A callback function that will be called with the created app, based on the provided options. |

#### Returns

`Command`

The commander command object, awaiting .parse() to be called

#### Defined in

[app/factory.ts:116](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/factory.ts#L116)
