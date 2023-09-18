# Class: CLIInterface

[app/event/cli](../wiki/app.event.cli).CLIInterface

This class handles the input/output to the command line

## Table of contents

### Constructors

- [constructor](../wiki/app.event.cli.CLIInterface#constructor)

### Properties

- [progressBar](../wiki/app.event.cli.CLIInterface#progressbar)

### Methods

- [getDateTime](../wiki/app.event.cli.CLIInterface#getdatetime)
- [getHorizontalLine](../wiki/app.event.cli.CLIInterface#gethorizontalline)
- [print](../wiki/app.event.cli.CLIInterface#print)
- [printError](../wiki/app.event.cli.CLIInterface#printerror)
- [printWarning](../wiki/app.event.cli.CLIInterface#printwarning)

## Constructors

### constructor

• **new CLIInterface**()

Creates a new CLI interface based on the provided components

#### Defined in

[app/event/cli.ts:20](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/event/cli.ts#L20)

## Properties

### progressBar

• **progressBar**: `SingleBar`

The progress bar, shown while fetching remote assets

#### Defined in

[app/event/cli.ts:15](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/event/cli.ts#L15)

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

[app/event/cli.ts:282](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/event/cli.ts#L282)

___

### getHorizontalLine

▸ **getHorizontalLine**(): `string`

#### Returns

`string`

A horizontal line of the width of the screen

#### Defined in

[app/event/cli.ts:274](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/event/cli.ts#L274)

___

### print

▸ **print**(`msg`): `void`

Will print the message to the console

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | `string` | The message to be printed |

#### Returns

`void`

#### Defined in

[app/event/cli.ts:250](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/event/cli.ts#L250)

___

### printError

▸ **printError**(`err`): `void`

Prints an error

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `err` | `string` | The error string |

#### Returns

`void`

#### Defined in

[app/event/cli.ts:266](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/event/cli.ts#L266)

___

### printWarning

▸ **printWarning**(`msg`): `void`

Prints a warning

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | `string` | The warning string |

#### Returns

`void`

#### Defined in

[app/event/cli.ts:258](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/event/cli.ts#L258)
