# Module: app/factory

## Table of contents

### Type Aliases

- [iCPSAppOptions](../wiki/app.factory#icpsappoptions)

### Functions

- [appFactory](../wiki/app.factory#appfactory)

## Type Aliases

### iCPSAppOptions

Ƭ **iCPSAppOptions**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `dataDir` | `string` |
| `downloadThreads` | `number` |
| `enableCrashReporting` | `boolean` |
| `exportMetrics` | `boolean` |
| `failOnMfa` | `boolean` |
| `force` | `boolean` |
| `logLevel` | `string` |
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
| `trustToken` | `string` |
| `username` | `string` |

#### Defined in

[src/app/factory.ts:84](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/factory.ts#L84)

## Functions

### appFactory

▸ **appFactory**(`argv`): [`iCPSApp`](../wiki/app.icloud-app.iCPSApp)

This function will parse the provided string array and environment variables and return the correct application object.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `argv` | `string`[] | The argument vector to be parsed |

#### Returns

[`iCPSApp`](../wiki/app.icloud-app.iCPSApp)

- The appropriate iCloudApp object, ready to run

#### Defined in

[src/app/factory.ts:111](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/factory.ts#L111)
