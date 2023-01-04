# Class: CLIInterface

[app/event/cli](../wiki/app.event.cli).CLIInterface

This class handles the input/output to the command line

## Implements

- [`EventHandler`](../wiki/app.event.event-handler.EventHandler)

## Table of contents

### Constructors

- [constructor](../wiki/app.event.cli.CLIInterface#constructor)

### Properties

- [enableCLIOutput](../wiki/app.event.cli.CLIInterface#enableclioutput)
- [logger](../wiki/app.event.cli.CLIInterface#logger)
- [progressBar](../wiki/app.event.cli.CLIInterface#progressbar)
- [suppressWarnings](../wiki/app.event.cli.CLIInterface#suppresswarnings)

### Methods

- [getDateTime](../wiki/app.event.cli.CLIInterface#getdatetime)
- [getHorizontalLine](../wiki/app.event.cli.CLIInterface#gethorizontalline)
- [handleArchiveEngine](../wiki/app.event.cli.CLIInterface#handlearchiveengine)
- [handleDaemonApp](../wiki/app.event.cli.CLIInterface#handledaemonapp)
- [handleErrorHandler](../wiki/app.event.cli.CLIInterface#handleerrorhandler)
- [handleICloud](../wiki/app.event.cli.CLIInterface#handleicloud)
- [handleSyncEngine](../wiki/app.event.cli.CLIInterface#handlesyncengine)
- [print](../wiki/app.event.cli.CLIInterface#print)
- [printFatalError](../wiki/app.event.cli.CLIInterface#printfatalerror)
- [printWarning](../wiki/app.event.cli.CLIInterface#printwarning)
- [registerObjects](../wiki/app.event.cli.CLIInterface#registerobjects)

## Constructors

### constructor

• **new CLIInterface**(`options`, `errorHandler`)

Creates a new CLI interface based on the provided components

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | `OptionValues` | Parsed CLI Options |
| `errorHandler` | [`ErrorHandler`](../wiki/app.event.error-handler.ErrorHandler) | Optionally a error handler to listen for events |

#### Defined in

[src/app/event/cli.ts:44](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/app/event/cli.ts#L44)

## Properties

### enableCLIOutput

• **enableCLIOutput**: `boolean`

Indicates if this class should write to the console or the log file

#### Defined in

[src/app/event/cli.ts:33](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/app/event/cli.ts#L33)

___

### logger

• `Private` **logger**: `Logger`

Default logger for the class

#### Defined in

[src/app/event/cli.ts:24](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/app/event/cli.ts#L24)

___

### progressBar

• **progressBar**: `SingleBar`

The progress bar, shown while fetching remote assets

#### Defined in

[src/app/event/cli.ts:29](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/app/event/cli.ts#L29)

___

### suppressWarnings

• **suppressWarnings**: `boolean`

Indicates, if non-critical warnings should be shown in the UI

#### Defined in

[src/app/event/cli.ts:37](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/app/event/cli.ts#L37)

## Methods

### getDateTime

▸ **getDateTime**(`date?`): `string`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `date` | `Date` | An optional date to convert instead of now() |

#### Returns

`string`

A local date time string

#### Defined in

[src/app/event/cli.ts:112](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/app/event/cli.ts#L112)

___

### getHorizontalLine

▸ **getHorizontalLine**(): `string`

#### Returns

`string`

A horizontal line

#### Defined in

[src/app/event/cli.ts:104](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/app/event/cli.ts#L104)

___

### handleArchiveEngine

▸ `Private` **handleArchiveEngine**(`archiveEngine`): `void`

Listens to Archive Engine events and provides CLI output

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `archiveEngine` | [`ArchiveEngine`](../wiki/lib.archive-engine.archive-engine.ArchiveEngine) | The Archive Engine object to listen on |

#### Returns

`void`

#### Defined in

[src/app/event/cli.ts:262](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/app/event/cli.ts#L262)

___

### handleDaemonApp

▸ `Private` **handleDaemonApp**(`daemon`): `void`

Handles events emitted from the daemon app

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `daemon` | [`DaemonAppEvents`](../wiki/app.icloud-app.DaemonAppEvents) | The daemon app event emitter |

#### Returns

`void`

#### Defined in

[src/app/event/cli.ts:302](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/app/event/cli.ts#L302)

___

### handleErrorHandler

▸ `Private` **handleErrorHandler**(`errorHandler`): `void`

Listens to Error Handler events and provides CLI output

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `errorHandler` | [`ErrorHandler`](../wiki/app.event.error-handler.ErrorHandler) | The Error Handler object to listen on |

#### Returns

`void`

#### Defined in

[src/app/event/cli.ts:286](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/app/event/cli.ts#L286)

___

### handleICloud

▸ `Private` **handleICloud**(`iCloud`): `void`

Listens to iCloud events and provides CLI output

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iCloud` | [`iCloud`](../wiki/lib.icloud.icloud.iCloud) | The iCloud object to listen on |

#### Returns

`void`

#### Defined in

[src/app/event/cli.ts:147](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/app/event/cli.ts#L147)

___

### handleSyncEngine

▸ `Private` **handleSyncEngine**(`syncEngine`): `void`

Listens to Sync Engine events and provides CLI output

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `syncEngine` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | The Sync Engine object to listen on |

#### Returns

`void`

#### Defined in

[src/app/event/cli.ts:186](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/app/event/cli.ts#L186)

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

[src/app/event/cli.ts:72](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/app/event/cli.ts#L72)

___

### printFatalError

▸ **printFatalError**(`err`): `void`

Prints a fatal error

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `err` | `string` | The error string |

#### Returns

`void`

#### Defined in

[src/app/event/cli.ts:94](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/app/event/cli.ts#L94)

___

### printWarning

▸ **printWarning**(`msg`): `void`

Prints a warning

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | `string` | The message string |

#### Returns

`void`

#### Defined in

[src/app/event/cli.ts:86](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/app/event/cli.ts#L86)

___

### registerObjects

▸ **registerObjects**(`...objects`): `void`

Starts listening on class specific events on the provided object for status printing

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...objects` | `EventEmitter`[] | The EventEmitter |

#### Returns

`void`

#### Implementation of

[EventHandler](../wiki/app.event.event-handler.EventHandler).[registerObjects](../wiki/app.event.event-handler.EventHandler#registerobjects)

#### Defined in

[src/app/event/cli.ts:120](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/app/event/cli.ts#L120)
