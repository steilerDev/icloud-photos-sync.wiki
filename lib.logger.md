# Module: lib/logger

## Table of contents

### Variables

- [colors](../wiki/lib.logger#colors)

### Functions

- [setupLogger](../wiki/lib.logger#setuplogger)

## Variables

### colors

• **colors**: `Object`

Logger color definitions

#### Type declaration

| Name | Type |
| :------ | :------ |
| `DEBUG` | `ChalkInstance` |
| `ERROR` | `ChalkInstance` |
| `INFO` | `ChalkInstance` |
| `TRACE` | `ChalkInstance` |
| `WARN` | `ChalkInstance` |

#### Defined in

[logger.ts:8](https://github.com/steilerDev/icloud-photos-sync/blob/0f15b7d/rootfs/opt/icloud-photos-sync/src/lib/logger.ts#L8)

## Functions

### setupLogger

▸ **setupLogger**(`logLevel`): `void`

Logger setup including the configuration of logger prefix

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `logLevel` | `string` | The log level for this application |

#### Returns

`void`

#### Defined in

[logger.ts:26](https://github.com/steilerDev/icloud-photos-sync/blob/0f15b7d/rootfs/opt/icloud-photos-sync/src/lib/logger.ts#L26)
