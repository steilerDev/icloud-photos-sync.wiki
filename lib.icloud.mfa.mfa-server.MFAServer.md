# Class: MFAServer

[lib/icloud/mfa/mfa-server](../wiki/lib.icloud.mfa.mfa-server).MFAServer

This objects starts a server, that will listen to incoming MFA codes and other MFA related commands
todo - Implement re-request of MFA code

## Hierarchy

- `EventEmitter`

  ↳ **`MFAServer`**

## Table of contents

### Constructors

- [constructor](../wiki/lib.icloud.mfa.mfa-server.MFAServer#constructor)

### Properties

- [logger](../wiki/lib.icloud.mfa.mfa-server.MFAServer#logger)
- [mfaMethod](../wiki/lib.icloud.mfa.mfa-server.MFAServer#mfamethod)
- [port](../wiki/lib.icloud.mfa.mfa-server.MFAServer#port)
- [server](../wiki/lib.icloud.mfa.mfa-server.MFAServer#server)

### Methods

- [handleMFACode](../wiki/lib.icloud.mfa.mfa-server.MFAServer#handlemfacode)
- [handleMFAResend](../wiki/lib.icloud.mfa.mfa-server.MFAServer#handlemfaresend)
- [handleRequest](../wiki/lib.icloud.mfa.mfa-server.MFAServer#handlerequest)
- [sendResponse](../wiki/lib.icloud.mfa.mfa-server.MFAServer#sendresponse)
- [startServer](../wiki/lib.icloud.mfa.mfa-server.MFAServer#startserver)
- [stopServer](../wiki/lib.icloud.mfa.mfa-server.MFAServer#stopserver)

## Constructors

### constructor

• **new MFAServer**(`port?`)

Creates the server object

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `port` | `number` | `80` | The port to listen on, defaults to 80 |

#### Overrides

EventEmitter.constructor

#### Defined in

[src/lib/icloud/mfa/mfa-server.ts:39](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/lib/icloud/mfa/mfa-server.ts#L39)

## Properties

### logger

• `Private` **logger**: `Logger`

Default logger for this class

#### Defined in

[src/lib/icloud/mfa/mfa-server.ts:18](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/lib/icloud/mfa/mfa-server.ts#L18)

___

### mfaMethod

• **mfaMethod**: [`MFAMethod`](../wiki/lib.icloud.mfa.mfa-method.MFAMethod)

Holds the MFA method used for this server

#### Defined in

[src/lib/icloud/mfa/mfa-server.ts:33](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/lib/icloud/mfa/mfa-server.ts#L33)

___

### port

• **port**: `number`

Port to start server on

#### Defined in

[src/lib/icloud/mfa/mfa-server.ts:28](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/lib/icloud/mfa/mfa-server.ts#L28)

___

### server

• **server**: `Server`<typeof `IncomingMessage`, typeof `ServerResponse`\>

The server object

#### Defined in

[src/lib/icloud/mfa/mfa-server.ts:23](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/lib/icloud/mfa/mfa-server.ts#L23)

## Methods

### handleMFACode

▸ **handleMFACode**(`req`, `res`): `void`

This function will handle requests send to the MFA Code Input Endpoint

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `req` | `IncomingMessage` | The HTTP request object |
| `res` | `ServerResponse`<`IncomingMessage`\> | The HTTP response object |

#### Returns

`void`

#### Defined in

[src/lib/icloud/mfa/mfa-server.ts:94](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/lib/icloud/mfa/mfa-server.ts#L94)

___

### handleMFAResend

▸ **handleMFAResend**(`req`, `res`): `void`

This function will handle the request send to the MFA Code Resend Endpoint

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `req` | `IncomingMessage` | The HTTP request object |
| `res` | `ServerResponse`<`IncomingMessage`\> | The HTTP response object |

#### Returns

`void`

#### Defined in

[src/lib/icloud/mfa/mfa-server.ts:113](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/lib/icloud/mfa/mfa-server.ts#L113)

___

### handleRequest

▸ **handleRequest**(`req`, `res`): `void`

Handles incoming http requests

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `req` | `IncomingMessage` | The HTTP request object |
| `res` | `ServerResponse`<`IncomingMessage`\> | The HTTP response object |

#### Returns

`void`

#### Defined in

[src/lib/icloud/mfa/mfa-server.ts:67](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/lib/icloud/mfa/mfa-server.ts#L67)

___

### sendResponse

▸ **sendResponse**(`res`, `code`, `msg`): `void`

This function will send a response, based on its input variables

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `res` | `ServerResponse`<`IncomingMessage`\> | The response object, to send the response to |
| `code` | `number` | The status code for the response |
| `msg` | `string` | The message included in the response |

#### Returns

`void`

#### Defined in

[src/lib/icloud/mfa/mfa-server.ts:141](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/lib/icloud/mfa/mfa-server.ts#L141)

___

### startServer

▸ **startServer**(): `void`

Starts the server and listens for incoming requests to perform MFA actions

#### Returns

`void`

#### Defined in

[src/lib/icloud/mfa/mfa-server.ts:53](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/lib/icloud/mfa/mfa-server.ts#L53)

___

### stopServer

▸ **stopServer**(): `void`

Stops the server

#### Returns

`void`

#### Defined in

[src/lib/icloud/mfa/mfa-server.ts:149](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/lib/icloud/mfa/mfa-server.ts#L149)
