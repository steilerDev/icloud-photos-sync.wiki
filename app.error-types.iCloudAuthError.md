# Class: iCloudAuthError

[app/error-types](../wiki/app.error-types).iCloudAuthError

Error class for iCloud Auth related errors

## Hierarchy

- [`iCPSError`](../wiki/app.error-types.iCPSError)

  ↳ **`iCloudAuthError`**

## Table of contents

### Constructors

- [constructor](../wiki/app.error-types.iCloudAuthError#constructor)

### Properties

- [cause](../wiki/app.error-types.iCloudAuthError#cause)
- [context](../wiki/app.error-types.iCloudAuthError#context)
- [message](../wiki/app.error-types.iCloudAuthError#message)
- [sev](../wiki/app.error-types.iCloudAuthError#sev)

### Methods

- [addCause](../wiki/app.error-types.iCloudAuthError#addcause)
- [addContext](../wiki/app.error-types.iCloudAuthError#addcontext)
- [getContext](../wiki/app.error-types.iCloudAuthError#getcontext)
- [getDescription](../wiki/app.error-types.iCloudAuthError#getdescription)
- [fatalError](../wiki/app.error-types.iCloudAuthError#fatalerror)
- [toiCPSError](../wiki/app.error-types.iCloudAuthError#toicpserror)

## Constructors

### constructor

• **new iCloudAuthError**(`cause`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `cause` | `string` |

#### Overrides

[iCPSError](../wiki/app.error-types.iCPSError).[constructor](../wiki/app.error-types.iCPSError#constructor)

#### Defined in

[src/app/error-types.ts:154](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/app/error-types.ts#L154)

## Properties

### cause

• `Optional` **cause**: `Error`

Optional cause of this error

#### Inherited from

[iCPSError](../wiki/app.error-types.iCPSError).[cause](../wiki/app.error-types.iCPSError#cause)

#### Defined in

[src/app/error-types.ts:18](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/app/error-types.ts#L18)

___

### context

• **context**: `any` = `{}`

Additional 'free form' context

#### Inherited from

[iCPSError](../wiki/app.error-types.iCPSError).[context](../wiki/app.error-types.iCPSError#context)

#### Defined in

[src/app/error-types.ts:23](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/app/error-types.ts#L23)

___

### message

• **message**: `string`

Message of this error

#### Inherited from

[iCPSError](../wiki/app.error-types.iCPSError).[message](../wiki/app.error-types.iCPSError#message)

#### Defined in

[src/app/error-types.ts:13](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/app/error-types.ts#L13)

___

### sev

• **sev**: [`Severity`](../wiki/app.error-types#severity)

The severity of this error

#### Inherited from

[iCPSError](../wiki/app.error-types.iCPSError).[sev](../wiki/app.error-types.iCPSError#sev)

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

#### Inherited from

[iCPSError](../wiki/app.error-types.iCPSError).[addCause](../wiki/app.error-types.iCPSError#addcause)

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

#### Inherited from

[iCPSError](../wiki/app.error-types.iCPSError).[addContext](../wiki/app.error-types.iCPSError#addcontext)

#### Defined in

[src/app/error-types.ts:59](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/app/error-types.ts#L59)

___

### getContext

▸ **getContext**(): `any`

#### Returns

`any`

The context for this object, including the context of optional causing errors

#### Inherited from

[iCPSError](../wiki/app.error-types.iCPSError).[getContext](../wiki/app.error-types.iCPSError#getcontext)

#### Defined in

[src/app/error-types.ts:86](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/app/error-types.ts#L86)

___

### getDescription

▸ **getDescription**(): `string`

#### Returns

`string`

A description for this error, containing its cause chain's description

#### Inherited from

[iCPSError](../wiki/app.error-types.iCPSError).[getDescription](../wiki/app.error-types.iCPSError#getdescription)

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

#### Inherited from

[iCPSError](../wiki/app.error-types.iCPSError).[fatalError](../wiki/app.error-types.iCPSError#fatalerror)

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

#### Inherited from

[iCPSError](../wiki/app.error-types.iCPSError).[toiCPSError](../wiki/app.error-types.iCPSError#toicpserror)

#### Defined in

[src/app/error-types.ts:108](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/app/error-types.ts#L108)
