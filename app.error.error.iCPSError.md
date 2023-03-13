# Class: iCPSError

[app/error/error](../wiki/app.error.error).iCPSError

Base class for this tool's error type

## Hierarchy

- `Error`

  ↳ **`iCPSError`**

## Table of contents

### Constructors

- [constructor](../wiki/app.error.error.iCPSError#constructor)

### Properties

- [cause](../wiki/app.error.error.iCPSError#cause)
- [code](../wiki/app.error.error.iCPSError#code)
- [context](../wiki/app.error.error.iCPSError#context)
- [message](../wiki/app.error.error.iCPSError#message)
- [messages](../wiki/app.error.error.iCPSError#messages)
- [sev](../wiki/app.error.error.iCPSError#sev)

### Methods

- [addCause](../wiki/app.error.error.iCPSError#addcause)
- [addContext](../wiki/app.error.error.iCPSError#addcontext)
- [addMessage](../wiki/app.error.error.iCPSError#addmessage)
- [getDescription](../wiki/app.error.error.iCPSError#getdescription)
- [getRootErrorCode](../wiki/app.error.error.iCPSError#getrooterrorcode)
- [setWarning](../wiki/app.error.error.iCPSError#setwarning)
- [toiCPSError](../wiki/app.error.error.iCPSError#toicpserror)

## Constructors

### constructor

• **new iCPSError**(`err`)

Creates an application specific error using the provided

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `err` | [`ErrorStruct`](../wiki/app.error.error-codes#errorstruct) | The error structure |

#### Overrides

Error.constructor

#### Defined in

[src/app/error/error.ts:43](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/error/error.ts#L43)

## Properties

### cause

• `Optional` **cause**: `Error`

Optional cause of this error

#### Overrides

Error.cause

#### Defined in

[src/app/error/error.ts:22](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/error/error.ts#L22)

___

### code

• **code**: `string`

The error code of this error

#### Defined in

[src/app/error/error.ts:17](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/error/error.ts#L17)

___

### context

• **context**: `any` = `{}`

Additional 'free form' context - to be uploaded to error reporting solution

#### Defined in

[src/app/error/error.ts:27](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/error/error.ts#L27)

___

### message

• **message**: `string`

Message of this error

#### Overrides

Error.message

#### Defined in

[src/app/error/error.ts:12](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/error/error.ts#L12)

___

### messages

• **messages**: `string`[] = `[]`

Additional message, to be presented to the user

#### Defined in

[src/app/error/error.ts:32](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/error/error.ts#L32)

___

### sev

• **sev**: `Severity`

The severity of this error - fatal by default

#### Defined in

[src/app/error/error.ts:37](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/error/error.ts#L37)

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

[src/app/error/error.ts:59](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/error/error.ts#L59)

___

### addContext

▸ **addContext**(`key`, `ctx`): [`iCPSError`](../wiki/app.error.error.iCPSError)

Adds a random object to this error as context for error reporting

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `key` | `string` | The key to store the object |
| `ctx` | `any` | The context |

#### Returns

[`iCPSError`](../wiki/app.error.error.iCPSError)

This object for chaining convenience

#### Defined in

[src/app/error/error.ts:78](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/error/error.ts#L78)

___

### addMessage

▸ **addMessage**(`msg`): [`iCPSError`](../wiki/app.error.error.iCPSError)

Adds an additional message to this error's message to provide the user with more information

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | `string` | The message to be added |

#### Returns

[`iCPSError`](../wiki/app.error.error.iCPSError)

This object for chaining convenience

#### Defined in

[src/app/error/error.ts:88](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/error/error.ts#L88)

___

### getDescription

▸ **getDescription**(): `string`

#### Returns

`string`

A description for this error, containing its cause chain's description

#### Defined in

[src/app/error/error.ts:106](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/error/error.ts#L106)

___

### getRootErrorCode

▸ **getRootErrorCode**(): `string`

#### Returns

`string`

the error code for the first thrown iCPSError

#### Defined in

[src/app/error/error.ts:128](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/error/error.ts#L128)

___

### setWarning

▸ **setWarning**(): [`iCPSError`](../wiki/app.error.error.iCPSError)

Sets the severity of this error to warning

#### Returns

[`iCPSError`](../wiki/app.error.error.iCPSError)

This object for chaining convenience

#### Defined in

[src/app/error/error.ts:97](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/error/error.ts#L97)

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

[src/app/error/error.ts:149](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/error/error.ts#L149)
