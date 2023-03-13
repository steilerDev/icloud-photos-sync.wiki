# Module: lib/logger

## Table of contents

### Variables

- [logFile](../wiki/lib.logger#logfile)

### Functions

- [getLogger](../wiki/lib.logger#getlogger)
- [setupLogger](../wiki/lib.logger#setuplogger)

## Variables

### logFile

• **logFile**: `string`

#### Defined in

[src/lib/logger.ts:26](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/logger.ts#L26)

## Functions

### getLogger

▸ **getLogger**(`instance`): `log.Logger`

Returns the class specific logger

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `instance` | `any` | The instance asking for a logger |

#### Returns

`log.Logger`

The class specific logger, unless it cannot be found, then the root logger is returned

#### Defined in

[src/lib/logger.ts:88](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/logger.ts#L88)

___

### setupLogger

▸ **setupLogger**(`options`): `void`

Logger setup including the configuration of logger prefix
Should only be called once - has guard in place so this does not happen

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`iCPSAppOptions`](../wiki/app.factory#icpsappoptions) |

#### Returns

`void`

#### Defined in

[src/lib/logger.ts:33](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/logger.ts#L33)
