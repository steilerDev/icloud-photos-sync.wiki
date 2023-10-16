# Class: LogInterface

[app/event/log](../wiki/app.event.log).LogInterface

This class handles the input/output to a log file

## Table of contents

### Constructors

- [constructor](../wiki/app.event.log.LogInterface#constructor)

### Properties

- [logFileDescriptor](../wiki/app.event.log.LogInterface#logfiledescriptor)

### Methods

- [logMessage](../wiki/app.event.log.LogInterface#logmessage)

## Constructors

### constructor

• **new LogInterface**()

#### Defined in

[app/event/log.ts:26](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/event/log.ts#L26)

## Properties

### logFileDescriptor

• `Private` **logFileDescriptor**: `number`

The opened file descriptor of the log file

#### Defined in

[app/event/log.ts:24](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/event/log.ts#L24)

## Methods

### logMessage

▸ `Private` **logMessage**(`level`, `source`, `msg`): `void`

Logs a message to the log file

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `level` | [`LogLevel`](../wiki/app.event.log.LogLevel) | The log level |
| `source` | `any` | The source of the message, either a string of an object instance |
| `msg` | `string` | The message to log |

#### Returns

`void`

#### Defined in

[app/event/log.ts:89](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/event/log.ts#L89)
