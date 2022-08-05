# Class: CLIInterface

[lib/cli](../wiki/lib.cli).CLIInterface

## Table of contents

### Constructors

- [constructor](../wiki/lib.cli.CLIInterface#constructor)

### Properties

- [enableCLIOutput](../wiki/lib.cli.CLIInterface#enableclioutput)
- [logger](../wiki/lib.cli.CLIInterface#logger)
- [progressBar](../wiki/lib.cli.CLIInterface#progressbar)

### Methods

- [fatalError](../wiki/lib.cli.CLIInterface#fatalerror)
- [getDateTime](../wiki/lib.cli.CLIInterface#getdatetime)
- [getHorizontalLine](../wiki/lib.cli.CLIInterface#gethorizontalline)
- [print](../wiki/lib.cli.CLIInterface#print)
- [setupCLISyncEngineInterface](../wiki/lib.cli.CLIInterface#setupclisyncengineinterface)
- [setupCLIiCloudInterface](../wiki/lib.cli.CLIInterface#setupcliicloudinterface)
- [getCLIOptions](../wiki/lib.cli.CLIInterface#getclioptions)

## Constructors

### constructor

• **new CLIInterface**(`cliOpts`, `iCloud`, `syncEngine`)

Creates a new CLI interface based on the provided components

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cliOpts` | `OptionValues` | The options read from the interface |
| `iCloud` | [`iCloud`](../wiki/lib.icloud.icloud.iCloud) | The iCloud connection |
| `syncEngine` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | The Sync Engine |

#### Defined in

[lib/cli.ts:33](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/cli.ts#L33)

## Properties

### enableCLIOutput

• **enableCLIOutput**: `boolean`

Indicates if this class should write to the console or the log file

#### Defined in

[lib/cli.ts:25](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/cli.ts#L25)

___

### logger

• `Private` **logger**: `Logger`

Default logger for the class

#### Defined in

[lib/cli.ts:16](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/cli.ts#L16)

___

### progressBar

• **progressBar**: `SingleBar`

The progress bar, shown while fetching remote assets

#### Defined in

[lib/cli.ts:21](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/cli.ts#L21)

## Methods

### fatalError

▸ **fatalError**(`err`): `void`

Logs a fatal error and exits the application

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `err` | `string` | The error message to display |

#### Returns

`void`

#### Defined in

[lib/cli.ts:130](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/cli.ts#L130)

___

### getDateTime

▸ **getDateTime**(): `string`

#### Returns

`string`

A local date time string

#### Defined in

[lib/cli.ts:149](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/cli.ts#L149)

___

### getHorizontalLine

▸ **getHorizontalLine**(): `string`

#### Returns

`string`

A horizontal line

#### Defined in

[lib/cli.ts:141](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/cli.ts#L141)

___

### print

▸ **print**(`msg`): `void`

Will print the message to the correct target (console or log file)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | `string` | The message to be printed, or 'undefined' if message should be ignored |

#### Returns

`void`

#### Defined in

[lib/cli.ts:116](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/cli.ts#L116)

___

### setupCLISyncEngineInterface

▸ **setupCLISyncEngineInterface**(`syncEngine`): `void`

Listens to Sync Engine events and provides CLI output

#### Parameters

| Name | Type |
| :------ | :------ |
| `syncEngine` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) |

#### Returns

`void`

#### Defined in

[lib/cli.ts:195](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/cli.ts#L195)

___

### setupCLIiCloudInterface

▸ **setupCLIiCloudInterface**(`iCloud`): `void`

Listens to iCloud events and provides CLI output

#### Parameters

| Name | Type |
| :------ | :------ |
| `iCloud` | [`iCloud`](../wiki/lib.icloud.icloud.iCloud) |

#### Returns

`void`

#### Defined in

[lib/cli.ts:156](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/cli.ts#L156)

___

### getCLIOptions

▸ `Static` **getCLIOptions**(): `OptionValues`

Processing CLI arguments

#### Returns

`OptionValues`

The parsed values from the commandline/environment variables

#### Defined in

[lib/cli.ts:75](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/cli.ts#L75)
