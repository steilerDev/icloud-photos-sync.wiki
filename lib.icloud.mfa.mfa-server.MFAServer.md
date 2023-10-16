# Class: MFAServer

[lib/icloud/mfa/mfa-server](../wiki/lib.icloud.mfa.mfa-server).MFAServer

This objects starts a server, that will listen to incoming MFA codes and other MFA related commands

## Table of contents

### Constructors

- [constructor](../wiki/lib.icloud.mfa.mfa-server.MFAServer#constructor)

### Properties

- [mfaMethod](../wiki/lib.icloud.mfa.mfa-server.MFAServer#mfamethod)
- [mfaTimeout](../wiki/lib.icloud.mfa.mfa-server.MFAServer#mfatimeout)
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

• **new MFAServer**()

Creates the server object
 iCPSEventMFA.ERROR - When an error associated to the server occurs - Provides iCPSError as argument

#### Defined in

[lib/icloud/mfa/mfa-server.ts:45](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/mfa/mfa-server.ts#L45)

## Properties

### mfaMethod

• **mfaMethod**: [`MFAMethod`](../wiki/lib.icloud.mfa.mfa-method.MFAMethod)

Holds the MFA method used for this server

#### Defined in

[lib/icloud/mfa/mfa-server.ts:34](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/mfa/mfa-server.ts#L34)

___

### mfaTimeout

• **mfaTimeout**: `Timeout`

Timer object to track timeout of MFA request

#### Defined in

[lib/icloud/mfa/mfa-server.ts:39](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/mfa/mfa-server.ts#L39)

___

### server

• **server**: `Server`<typeof `IncomingMessage`, typeof `ServerResponse`\>

The server object

#### Defined in

[lib/icloud/mfa/mfa-server.ts:29](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/mfa/mfa-server.ts#L29)

## Methods

### handleMFACode

▸ **handleMFACode**(`req`, `res`): `void`

This function will handle requests send to the MFA code input endpoint

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `req` | `IncomingMessage` | The HTTP request object |
| `res` | `ServerResponse`<`IncomingMessage`\> | The HTTP response object iCPSEventRuntimeWarning.MFA_ERROR - When the MFA code format is not as expected - Provides iCPSError as argument iCPSEventMFA.MFA_RECEIVED - When the MFA code was received - Provides MFA method and MFA code as arguments |

#### Returns

`void`

#### Defined in

[lib/icloud/mfa/mfa-server.ts:135](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/mfa/mfa-server.ts#L135)

___

### handleMFAResend

▸ **handleMFAResend**(`req`, `res`): `void`

This function will handle the request send to the MFA code resend endpoint

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `req` | `IncomingMessage` | The HTTP request object |
| `res` | `ServerResponse`<`IncomingMessage`\> | The HTTP response object iCPSEventRuntimeWarning.MFA_ERROR - When the MFA resend method is not as expected - Provides iCPSError as argument iCPSEventMFA.MFA_RESEND - When the MFA code resend was requested - Provides MFA method as argument |

#### Returns

`void`

#### Defined in

[lib/icloud/mfa/mfa-server.ts:158](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/mfa/mfa-server.ts#L158)

___

### handleRequest

▸ **handleRequest**(`req`, `res`): `void`

Handles incoming http requests

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `req` | `IncomingMessage` | The HTTP request object |
| `res` | `ServerResponse`<`IncomingMessage`\> | The HTTP response object iCPSEventRuntimeWarning.MFA_ERROR - When the request method or endpoint of server could not be found - Provides iCPSError as argument |

#### Returns

`void`

#### Defined in

[lib/icloud/mfa/mfa-server.ts:102](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/mfa/mfa-server.ts#L102)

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

[lib/icloud/mfa/mfa-server.ts:187](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/mfa/mfa-server.ts#L187)

___

### startServer

▸ **startServer**(): `void`

Starts the server and listens for incoming requests to perform MFA actions
 iCPSEventMFA.STARTED - When the server has started - Provides port number as argument
 iCPSEventMFA.MFA_NOT_PROVIDED - When the MFA code was not provided within timeout period - Provides MFA method and iCPSError as arguments
 iCPSEventMFA.ERROR - When an error associated to the server startup occurs - Provides iCPSError as argument

#### Returns

`void`

#### Defined in

[lib/icloud/mfa/mfa-server.ts:76](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/mfa/mfa-server.ts#L76)

___

### stopServer

▸ **stopServer**(): `void`

Stops the server and clears any outstanding timeout

#### Returns

`void`

#### Defined in

[lib/icloud/mfa/mfa-server.ts:195](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/mfa/mfa-server.ts#L195)
