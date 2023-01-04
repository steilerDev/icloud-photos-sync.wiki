# Class: iCPSError

[app/error-types](../wiki/app.error-types).iCPSError

Base class for this tool's error type

## Hierarchy

- `Error`

  ↳ **`iCPSError`**

  ↳↳ [`InterruptError`](../wiki/app.error-types.InterruptError)

  ↳↳ [`iCloudError`](../wiki/app.error-types.iCloudError)

  ↳↳ [`iCloudWarning`](../wiki/app.error-types.iCloudWarning)

  ↳↳ [`iCloudAuthError`](../wiki/app.error-types.iCloudAuthError)

  ↳↳ [`LibraryError`](../wiki/app.error-types.LibraryError)

  ↳↳ [`LibraryWarning`](../wiki/app.error-types.LibraryWarning)

  ↳↳ [`MFAWarning`](../wiki/app.error-types.MFAWarning)

  ↳↳ [`TokenError`](../wiki/app.error-types.TokenError)

  ↳↳ [`SyncError`](../wiki/app.error-types.SyncError)

  ↳↳ [`SyncWarning`](../wiki/app.error-types.SyncWarning)

  ↳↳ [`ArchiveError`](../wiki/app.error-types.ArchiveError)

  ↳↳ [`ArchiveWarning`](../wiki/app.error-types.ArchiveWarning)

  ↳↳ [`DaemonAppError`](../wiki/app.error-types.DaemonAppError)

## Table of contents

### Constructors

- [constructor](../wiki/app.error-types.iCPSError#constructor)

### Properties

- [cause](../wiki/app.error-types.iCPSError#cause)
- [context](../wiki/app.error-types.iCPSError#context)
- [message](../wiki/app.error-types.iCPSError#message)
- [sev](../wiki/app.error-types.iCPSError#sev)

### Methods

- [addCause](../wiki/app.error-types.iCPSError#addcause)
- [addContext](../wiki/app.error-types.iCPSError#addcontext)
- [getContext](../wiki/app.error-types.iCPSError#getcontext)
- [getDescription](../wiki/app.error-types.iCPSError#getdescription)
- [fatalError](../wiki/app.error-types.iCPSError#fatalerror)
- [toiCPSError](../wiki/app.error-types.iCPSError#toicpserror)

## Constructors

### constructor

• **new iCPSError**(`errorClass`, `message`, `sev`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `errorClass` | `Function` |
| `message` | `string` |
| `sev` | [`Severity`](../wiki/app.error-types#severity) |

#### Overrides

Error.constructor

#### Defined in

[src/app/error-types.ts:30](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/app/error-types.ts#L30)

## Properties

### cause

• `Optional` **cause**: `Error`

Optional cause of this error

#### Overrides

Error.cause

#### Defined in

[src/app/error-types.ts:18](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/app/error-types.ts#L18)

___

### context

• **context**: `any` = `{}`

Additional 'free form' context

#### Defined in

[src/app/error-types.ts:23](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/app/error-types.ts#L23)

___

### message

• **message**: `string`

Message of this error

#### Overrides

Error.message

#### Defined in

[src/app/error-types.ts:13](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/app/error-types.ts#L13)

___

### sev

• **sev**: [`Severity`](../wiki/app.error-types#severity)

The severity of this error

#### Defined in

[src/app/error-types.ts:28](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/app/error-types.ts#L28)

## Methods

### addCause

▸ **addCause**(`err`): [`iCPSError`](../wiki/app.error-types.iCPSError)

Adds the provided error as cause of this error

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `err` | `Error` | The cause of this error |

#### Returns

[`iCPSError`](../wiki/app.error-types.iCPSError)

This object for chaining convenience

#### Defined in

[src/app/error-types.ts:48](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/app/error-types.ts#L48)

___

### addContext

▸ **addContext**(`key`, `ctx`): [`iCPSError`](../wiki/app.error-types.iCPSError)

Adds a random object to this error as context for error reporting

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `key` | `string` | The key to store the object |
| `ctx` | `any` | The context |

#### Returns

[`iCPSError`](../wiki/app.error-types.iCPSError)

This object for chaining convenience

#### Defined in

[src/app/error-types.ts:59](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/app/error-types.ts#L59)

___

### getContext

▸ **getContext**(): `any`

#### Returns

`any`

The context for this object, including the context of optional causing errors

#### Defined in

[src/app/error-types.ts:86](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/app/error-types.ts#L86)

___

### getDescription

▸ **getDescription**(): `string`

#### Returns

`string`

A description for this error, containing its cause chain's description

#### Defined in

[src/app/error-types.ts:68](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/app/error-types.ts#L68)

___

### fatalError

▸ `Static` **fatalError**(`err`): `boolean`

Checks if the provided Error is iCPS & sev.fatal

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `err` | `unknown` | An unknown object |

#### Returns

`boolean`

True if the provided error is an iCPS error with severity FATAL or any object

#### Defined in

[src/app/error-types.ts:99](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/app/error-types.ts#L99)

___

### toiCPSError

▸ `Static` **toiCPSError**(`err`): [`iCPSError`](../wiki/app.error-types.iCPSError)

Makes sure that the provided err is an iCPSError

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `err` | `unknown` | The error that should be in iCPSError format |

#### Returns

[`iCPSError`](../wiki/app.error-types.iCPSError)

The error (if it already is an iCPSError), or a new iCPSError that attached the provided error as cause or context (depending on type)

#### Defined in

[src/app/error-types.ts:108](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/app/error-types.ts#L108)
