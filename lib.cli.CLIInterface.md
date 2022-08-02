# Class: CLIInterface

[lib/cli](../wiki/lib.cli).CLIInterface

## Table of contents

### Constructors

- [constructor](../wiki/lib.cli.CLIInterface#constructor)

### Properties

- [progressBar](../wiki/lib.cli.CLIInterface#progressbar)
- [instance](../wiki/lib.cli.CLIInterface#instance)

### Methods

- [setupCLISyncEngineInterface](../wiki/lib.cli.CLIInterface#setupclisyncengineinterface)
- [setupCLIiCloudInterface](../wiki/lib.cli.CLIInterface#setupcliicloudinterface)
- [createCLIInterface](../wiki/lib.cli.CLIInterface#createcliinterface)
- [fatalError](../wiki/lib.cli.CLIInterface#fatalerror)
- [getCLIOptions](../wiki/lib.cli.CLIInterface#getclioptions)
- [getDateTime](../wiki/lib.cli.CLIInterface#getdatetime)
- [getHorizontalLine](../wiki/lib.cli.CLIInterface#gethorizontalline)

## Constructors

### constructor

• **new CLIInterface**(`iCloud`, `syncEngine`)

Creates a new CLI interface based on the provided components

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iCloud` | [`iCloud`](../wiki/lib.icloud.icloud.iCloud) | The iCloud connection |
| `syncEngine` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | The Sync Engine |

#### Defined in

[lib/cli.ts:20](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/cli.ts#L20)

## Properties

### progressBar

• **progressBar**: `SingleBar`

#### Defined in

[lib/cli.ts:12](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/cli.ts#L12)

___

### instance

▪ `Static` **instance**: [`CLIInterface`](../wiki/lib.cli.CLIInterface)

#### Defined in

[lib/cli.ts:13](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/cli.ts#L13)

## Methods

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

[lib/cli.ts:165](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/cli.ts#L165)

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

[lib/cli.ts:126](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/cli.ts#L126)

___

### createCLIInterface

▸ `Static` **createCLIInterface**(`iCloud`, `syncEngine`): `void`

Initiates the CLI interface and connects it to the relevant components

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iCloud` | [`iCloud`](../wiki/lib.icloud.icloud.iCloud) | The iCloud object |
| `syncEngine` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | The Sync Engine object |

#### Returns

`void`

#### Defined in

[lib/cli.ts:51](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/cli.ts#L51)

___

### fatalError

▸ `Static` **fatalError**(`err`): `void`

Logs a fatal error and exits the application

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `err` | `string` | The error message to display |

#### Returns

`void`

#### Defined in

[lib/cli.ts:99](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/cli.ts#L99)

___

### getCLIOptions

▸ `Static` **getCLIOptions**(): `OptionValues`

Processing CLI arguments

#### Returns

`OptionValues`

The parsed values from the commandline/environment variables

#### Defined in

[lib/cli.ts:61](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/cli.ts#L61)

___

### getDateTime

▸ `Static` **getDateTime**(): `string`

#### Returns

`string`

A local date time string

#### Defined in

[lib/cli.ts:119](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/cli.ts#L119)

___

### getHorizontalLine

▸ `Static` **getHorizontalLine**(): `string`

#### Returns

`string`

A horizontal line

#### Defined in

[lib/cli.ts:111](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/cli.ts#L111)
