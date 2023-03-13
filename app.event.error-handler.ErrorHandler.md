# Class: ErrorHandler

[app/event/error-handler](../wiki/app.event.error-handler).ErrorHandler

This class handles errors thrown or `HANDLER_EVENT` emitted by classes of this application

## Hierarchy

- `EventEmitter`

  ↳ **`ErrorHandler`**

## Implements

- [`EventHandler`](../wiki/app.event.event-handler.EventHandler)

## Table of contents

### Constructors

- [constructor](../wiki/app.event.error-handler.ErrorHandler#constructor)

### Properties

- [btClient](../wiki/app.event.error-handler.ErrorHandler#btclient)
- [verbose](../wiki/app.event.error-handler.ErrorHandler#verbose)

### Methods

- [handle](../wiki/app.event.error-handler.ErrorHandler#handle)
- [registerObjects](../wiki/app.event.error-handler.ErrorHandler#registerobjects)
- [reportError](../wiki/app.event.error-handler.ErrorHandler#reporterror)
- [reportSyncStart](../wiki/app.event.error-handler.ErrorHandler#reportsyncstart)
- [cleanEnv](../wiki/app.event.error-handler.ErrorHandler#cleanenv)

## Constructors

### constructor

• **new ErrorHandler**(`options`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`iCPSAppOptions`](../wiki/app.factory#icpsappoptions) |

#### Overrides

EventEmitter.constructor

#### Defined in

[src/app/event/error-handler.ts:46](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/event/error-handler.ts#L46)

## Properties

### btClient

• `Optional` **btClient**: `BacktraceClient`

The error reporting client - if activated

#### Defined in

[src/app/event/error-handler.ts:39](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/event/error-handler.ts#L39)

___

### verbose

• **verbose**: `boolean` = `false`

Flag to indicate verbose error output

#### Defined in

[src/app/event/error-handler.ts:44](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/event/error-handler.ts#L44)

## Methods

### handle

▸ **handle**(`err`): `Promise`<`void`\>

Handles a given error. Report fatal errors and provide appropriate output.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `err` | `unknown` | The occurred error |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/app/event/error-handler.ts:81](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/event/error-handler.ts#L81)

___

### registerObjects

▸ **registerObjects**(`...objects`): `void`

Registers an event listener for `HANDLER_EVENT` on the provided object.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...objects` | `EventEmitter`[] | A list of EventEmitter, which will emit `HANDLER_EVENT` |

#### Returns

`void`

#### Implementation of

[EventHandler](../wiki/app.event.event-handler.EventHandler).[registerObjects](../wiki/app.event.event-handler.EventHandler#registerobjects)

#### Defined in

[src/app/event/error-handler.ts:116](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/event/error-handler.ts#L116)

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

- An unique error code

#### Defined in

[src/app/event/error-handler.ts:134](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/event/error-handler.ts#L134)

___

### reportSyncStart

▸ **reportSyncStart**(): `Promise`<`void`\>

Reports a scheduled sync start
Only runs if this.btClient is defined (i.e. error reporting is enabled)

#### Returns

`Promise`<`void`\>

#### Defined in

[src/app/event/error-handler.ts:154](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/event/error-handler.ts#L154)

___

### cleanEnv

▸ `Static` **cleanEnv**(): `void`

This function removes confidential data from the environment after parsing arguments, to make sure, nothing is collected.

#### Returns

`void`

#### Defined in

[src/app/event/error-handler.ts:165](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/event/error-handler.ts#L165)
