# Class: ErrorHandler

[app/event/error-handler](../wiki/app.event.error-handler).ErrorHandler

This class handles errors and error reporting

## Table of contents

### Constructors

- [constructor](../wiki/app.event.error-handler.ErrorHandler#constructor)

### Properties

- [btClient](../wiki/app.event.error-handler.ErrorHandler#btclient)

### Methods

- [compressStream](../wiki/app.event.error-handler.ErrorHandler#compressstream)
- [handleError](../wiki/app.event.error-handler.ErrorHandler#handleerror)
- [handleFiletype](../wiki/app.event.error-handler.ErrorHandler#handlefiletype)
- [prepareAttachments](../wiki/app.event.error-handler.ErrorHandler#prepareattachments)
- [prepareHarFile](../wiki/app.event.error-handler.ErrorHandler#prepareharfile)
- [prepareLogFile](../wiki/app.event.error-handler.ErrorHandler#preparelogfile)
- [registerBreadcrumbs](../wiki/app.event.error-handler.ErrorHandler#registerbreadcrumbs)
- [reportError](../wiki/app.event.error-handler.ErrorHandler#reporterror)
- [maskConfidentialData](../wiki/app.event.error-handler.ErrorHandler#maskconfidentialdata)

## Constructors

### constructor

• **new ErrorHandler**()

#### Defined in

[app/event/error-handler.ts:46](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/event/error-handler.ts#L46)

## Properties

### btClient

• `Optional` **btClient**: `BacktraceClient`

The error reporting client - if activated

#### Defined in

[app/event/error-handler.ts:44](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/event/error-handler.ts#L44)

## Methods

### compressStream

▸ **compressStream**(`data`): `Promise`<`Buffer`\>

Compresses the provided data stream into a Buffer object, using the brotli algorithm

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `Readable` | A readable stream of uncompressed data |

#### Returns

`Promise`<`Buffer`\>

A buffer containing the compressed data

#### Defined in

[app/event/error-handler.ts:442](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/event/error-handler.ts#L442)

___

### handleError

▸ **handleError**(`err`): `Promise`<`void`\>

Handles a given error, by providing error reporting (if enabled)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `err` | `unknown` | The occurred error iCPSEventRuntimeError.HANDLED_ERROR - providing the handled iCPSError as argument once the error was handled |

#### Returns

`Promise`<`void`\>

#### Defined in

[app/event/error-handler.ts:118](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/event/error-handler.ts#L118)

___

### handleFiletype

▸ **handleFiletype**(`_ext`, `_descriptor?`): `Promise`<`void`\>

Creates a specific error report, in case an unknown filetype descriptor/extension is detected

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `_ext` | `string` | The unknown extension |
| `_descriptor` | `string` | The unknown descriptor, can be empty |

#### Returns

`Promise`<`void`\>

#### Defined in

[app/event/error-handler.ts:137](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/event/error-handler.ts#L137)

___

### prepareAttachments

▸ **prepareAttachments**(): `Promise`<`BacktraceAttachment`<`unknown`\>[]\>

Prepares and compresses the error attachments

#### Returns

`Promise`<`BacktraceAttachment`<`unknown`\>[]\>

A promise that resolves to an array of buffer attachments

#### Defined in

[app/event/error-handler.ts:343](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/event/error-handler.ts#L343)

___

### prepareHarFile

▸ **prepareHarFile**(): `Promise`<`Buffer`\>

Prepares the HAR file for submission

#### Returns

`Promise`<`Buffer`\>

A promise that resolves to a Buffer holding the prepared HAR file, or undefined if no file is available - compressed using the brotli algorithm

#### Defined in

[app/event/error-handler.ts:417](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/event/error-handler.ts#L417)

___

### prepareLogFile

▸ **prepareLogFile**(): `Promise`<`Buffer`\>

Prepares the log file for submission.
This function extracts relevant parts of the log file, in order to streamline error reporting

#### Returns

`Promise`<`Buffer`\>

A promise that resolves to a Buffer holding the prepared log file - compressed using the brotli algorithm

#### Defined in

[app/event/error-handler.ts:370](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/event/error-handler.ts#L370)

___

### registerBreadcrumbs

▸ **registerBreadcrumbs**(): `void`

Registers event listeners to provide breadcrumbs

#### Returns

`void`

#### Defined in

[app/event/error-handler.ts:158](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/event/error-handler.ts#L158)

___

### reportError

▸ **reportError**(`err`): `Promise`<`string`\>

Reports the provided error to the error reporting backend

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `err` | [`iCPSError`](../wiki/app.error.error.iCPSError) | The occurred error |

#### Returns

`Promise`<`string`\>

- An unique error code for tracing

#### Defined in

[app/event/error-handler.ts:319](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/event/error-handler.ts#L319)

___

### maskConfidentialData

▸ `Static` **maskConfidentialData**(`input`): `string`

This function masks confidential data from the provided input string

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `input` | `string` | The input string to mask |

#### Returns

`string`

The string, with masked confidential data

#### Defined in

[app/event/error-handler.ts:458](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/app/event/error-handler.ts#L458)
