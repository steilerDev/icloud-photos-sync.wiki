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

[src/lib/icloud/mfa/mfa-server.ts:40](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-server.ts#L40)

## Properties

### logger

• `Private` **logger**: `Logger`

Default logger for this class

#### Defined in

[src/lib/icloud/mfa/mfa-server.ts:19](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-server.ts#L19)

___

### mfaMethod

• **mfaMethod**: [`MFAMethod`](../wiki/lib.icloud.mfa.mfa-method.MFAMethod)

Holds the MFA method used for this server

#### Defined in

[src/lib/icloud/mfa/mfa-server.ts:34](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-server.ts#L34)

___

### port

• **port**: `number`

Port to start server on

#### Defined in

[src/lib/icloud/mfa/mfa-server.ts:29](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-server.ts#L29)

___

### server

• **server**: `Server`<typeof `IncomingMessage`, typeof `ServerResponse`\>

The server object

#### Defined in

[src/lib/icloud/mfa/mfa-server.ts:24](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-server.ts#L24)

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

[src/lib/icloud/mfa/mfa-server.ts:101](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-server.ts#L101)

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

[src/lib/icloud/mfa/mfa-server.ts:123](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-server.ts#L123)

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

[src/lib/icloud/mfa/mfa-server.ts:68](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-server.ts#L68)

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

[src/lib/icloud/mfa/mfa-server.ts:152](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-server.ts#L152)

___

### startServer

▸ **startServer**(): `void`

Starts the server and listens for incoming requests to perform MFA actions

#### Returns

`void`

#### Defined in

[src/lib/icloud/mfa/mfa-server.ts:54](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-server.ts#L54)

___

### stopServer

▸ **stopServer**(): `void`

Stops the server

#### Returns

`void`

#### Defined in

[src/lib/icloud/mfa/mfa-server.ts:160](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-server.ts#L160)
