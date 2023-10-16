# Class: iCPSError

[app/error/error](../wiki/app.error.error).iCPSError

Custom error class

## Hierarchy

- `Error`

  ↳ **`iCPSError`**

## Table of contents

### Constructors

- [constructor](../wiki/app.error.error.iCPSError#constructor)

### Properties

- [btUUID](../wiki/app.error.error.iCPSError#btuuid)
- [cause](../wiki/app.error.error.iCPSError#cause)
- [code](../wiki/app.error.error.iCPSError#code)
- [context](../wiki/app.error.error.iCPSError#context)
- [message](../wiki/app.error.error.iCPSError#message)
- [messages](../wiki/app.error.error.iCPSError#messages)

### Methods

- [addCause](../wiki/app.error.error.iCPSError#addcause)
- [addContext](../wiki/app.error.error.iCPSError#addcontext)
- [addMessage](../wiki/app.error.error.iCPSError#addmessage)
- [getDescription](../wiki/app.error.error.iCPSError#getdescription)
- [getErrorCodeStack](../wiki/app.error.error.iCPSError#geterrorcodestack)
- [getRootErrorCode](../wiki/app.error.error.iCPSError#getrooterrorcode)
- [toiCPSError](../wiki/app.error.error.iCPSError#toicpserror)

## Constructors

### constructor

• **new iCPSError**(`err?`)

Creates an application specific error using the provided data

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `err` | [`ErrorStruct`](../wiki/app.error.error-codes#errorstruct) | `ERR_UNKNOWN` | The error structure |

#### Overrides

Error.constructor

#### Defined in

[app/error/error.ts:41](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/error/error.ts#L41)

## Properties

### btUUID

• `Optional` **btUUID**: `string` = `undefined`

If this error was reported, it will receive a UUID for future reference

#### Defined in

[app/error/error.ts:35](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/error/error.ts#L35)

___

### cause

• `Optional` **cause**: `Error`

Optional cause of this error

#### Overrides

Error.cause

#### Defined in

[app/error/error.ts:20](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/error/error.ts#L20)

___

### code

• **code**: `string`

The error code of this error

#### Defined in

[app/error/error.ts:15](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/error/error.ts#L15)

___

### context

• **context**: `any` = `{}`

Additional 'free form' context - to be uploaded to error reporting solution

#### Defined in

[app/error/error.ts:25](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/error/error.ts#L25)

___

### message

• **message**: `string`

Message of this error

#### Overrides

Error.message

#### Defined in

[app/error/error.ts:10](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/error/error.ts#L10)

___

### messages

• **messages**: `string`[] = `[]`

Additional message, to be presented to the user

#### Defined in

[app/error/error.ts:30](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/error/error.ts#L30)

## Methods

### addCause

▸ **addCause**(`err`): [`iCPSError`](../wiki/app.error.error.iCPSError)

Adds the provided error as cause of this error and applies the causing error's stack trace to maintain fingerprinting capabilities

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `err` | `Error` | The cause of this error |

#### Returns

[`iCPSError`](../wiki/app.error.error.iCPSError)

This object for chaining convenience

#### Defined in

[app/error/error.ts:57](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/error/error.ts#L57)

___

### addContext

▸ **addContext**(`key`, `ctx`): [`iCPSError`](../wiki/app.error.error.iCPSError)

Adds any object to this error as context for error reporting

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `key` | `string` | The key to store the object |
| `ctx` | `any` | The context |

#### Returns

[`iCPSError`](../wiki/app.error.error.iCPSError)

This object for chaining convenience

#### Defined in

[app/error/error.ts:76](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/error/error.ts#L76)

___

### addMessage

▸ **addMessage**(`...msg`): [`iCPSError`](../wiki/app.error.error.iCPSError)

Adds an additional message to this error's message to provide the user with more information

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...msg` | `string`[] | The message to be added |

#### Returns

[`iCPSError`](../wiki/app.error.error.iCPSError)

This object for chaining convenience

#### Defined in

[app/error/error.ts:86](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/error/error.ts#L86)

___

### getDescription

▸ **getDescription**(): `string`

#### Returns

`string`

A description for this error, containing its cause chain's description

#### Defined in

[app/error/error.ts:95](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/error/error.ts#L95)

___

### getErrorCodeStack

▸ **getErrorCodeStack**(`onlyICPSError?`): `string`[]

Returns the list of error codes associated to this error.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `onlyICPSError` | `boolean` | `false` | If set to true, will only take iCPS Errors into consideration |

#### Returns

`string`[]

The stack of thrown errors, where 'last()' is the root cause

#### Defined in

[app/error/error.ts:133](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/error/error.ts#L133)

___

### getRootErrorCode

▸ **getRootErrorCode**(`onlyICPSError?`): `string`

Returns the root error code for this error.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `onlyICPSError` | `boolean` | `false` | If set to true, will only take iCPS Errors into consideration |

#### Returns

`string`

the error code for the first thrown error

#### Defined in

[app/error/error.ts:123](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/error/error.ts#L123)

___

### toiCPSError

▸ `Static` **toiCPSError**(`err`): [`iCPSError`](../wiki/app.error.error.iCPSError)

Makes sure that the provided err is an iCPSError

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `err` | `unknown` | The error that should be in iCPSError format |

#### Returns

[`iCPSError`](../wiki/app.error.error.iCPSError)

The error (if it already is an iCPSError), or a new iCPSError that attached the provided error as cause or context (depending on type)

#### Defined in

[app/error/error.ts:163](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/error/error.ts#L163)
