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

### Methods

- [handle](../wiki/app.event.error-handler.ErrorHandler#handle)
- [registerObjects](../wiki/app.event.error-handler.ErrorHandler#registerobjects)
- [reportError](../wiki/app.event.error-handler.ErrorHandler#reporterror)
- [cleanEnv](../wiki/app.event.error-handler.ErrorHandler#cleanenv)

## Constructors

### constructor

• **new ErrorHandler**(`options`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `OptionValues` |

#### Overrides

EventEmitter.constructor

#### Defined in

[src/app/event/error-handler.ts:32](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/app/event/error-handler.ts#L32)

## Properties

### btClient

• `Optional` **btClient**: `BacktraceClient`

The error reporting client - if activated

#### Defined in

[src/app/event/error-handler.ts:30](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/app/event/error-handler.ts#L30)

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

[src/app/event/error-handler.ts:62](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/app/event/error-handler.ts#L62)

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

[src/app/event/error-handler.ts:93](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/app/event/error-handler.ts#L93)

___

### reportError

▸ **reportError**(`err`): `Promise`<`string`\>

Reports the provided error to the error reporting backend

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `err` | [`iCPSError`](../wiki/app.error-types.iCPSError) | The occurred error |

#### Returns

`Promise`<`string`\>

- An unique error code

#### Defined in

[src/app/event/error-handler.ts:106](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/app/event/error-handler.ts#L106)

___

### cleanEnv

▸ `Static` **cleanEnv**(): `void`

This function removes confidental data from the environment after parsing arguments, to make sure, nothing is collected.

#### Returns

`void`

#### Defined in

[src/app/event/error-handler.ts:130](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/app/event/error-handler.ts#L130)
