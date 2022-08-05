# Module: lib/logger

## Table of contents

### Functions

- [getLogger](../wiki/lib.logger#getlogger)
- [setupLogger](../wiki/lib.logger#setuplogger)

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

[lib/logger.ts:76](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/logger.ts#L76)

___

### setupLogger

▸ **setupLogger**(`cliOpts`): `void`

Logger setup including the configuration of logger prefix

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cliOpts` | `OptionValues` | The configuration options, read from the CLI |

#### Returns

`void`

#### Defined in

[lib/logger.ts:26](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/logger.ts#L26)
