# Class: MFAServer

[lib/icloud/mfa-server/mfa-server](../wiki/lib.icloud.mfa-server.mfa-server).MFAServer

This objects starts a server, that will listen to incoming MFA codes and other MFA related commands
todo - Implement re-request of MFA code

## Hierarchy

- `EventEmitter`

  ↳ **`MFAServer`**

## Table of contents

### Constructors

- [constructor](../wiki/lib.icloud.mfa-server.mfa-server.MFAServer#constructor)

### Properties

- [logger](../wiki/lib.icloud.mfa-server.mfa-server.MFAServer#logger)
- [port](../wiki/lib.icloud.mfa-server.mfa-server.MFAServer#port)
- [server](../wiki/lib.icloud.mfa-server.mfa-server.MFAServer#server)

### Methods

- [handleRequest](../wiki/lib.icloud.mfa-server.mfa-server.MFAServer#handlerequest)
- [startServer](../wiki/lib.icloud.mfa-server.mfa-server.MFAServer#startserver)
- [stopServer](../wiki/lib.icloud.mfa-server.mfa-server.MFAServer#stopserver)

## Constructors

### constructor

• **new MFAServer**(`port`)

Creates the server object

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `port` | `number` | The port to listen on |

#### Overrides

EventEmitter.constructor

#### Defined in

[lib/icloud/mfa-server/mfa-server.ts:30](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/mfa-server/mfa-server.ts#L30)

## Properties

### logger

• `Private` **logger**: `Logger`

Default logger for this class

#### Defined in

[lib/icloud/mfa-server/mfa-server.ts:14](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/mfa-server/mfa-server.ts#L14)

___

### port

• **port**: `number`

Port to start server on

#### Defined in

[lib/icloud/mfa-server/mfa-server.ts:24](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/mfa-server/mfa-server.ts#L24)

___

### server

• `Private` **server**: `Server`

The server object

#### Defined in

[lib/icloud/mfa-server/mfa-server.ts:19](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/mfa-server/mfa-server.ts#L19)

## Methods

### handleRequest

▸ **handleRequest**(`req`, `res`): `void`

Habdles incoming http requests

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `req` | `IncomingMessage` | The HTTP request object |
| `res` | `ServerResponse` | The HTTP response object |

#### Returns

`void`

#### Defined in

[lib/icloud/mfa-server/mfa-server.ts:57](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/mfa-server/mfa-server.ts#L57)

___

### startServer

▸ **startServer**(): `void`

Starts the server and listens for incoming requests to perform MFA actions

#### Returns

`void`

#### Defined in

[lib/icloud/mfa-server/mfa-server.ts:38](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/mfa-server/mfa-server.ts#L38)

___

### stopServer

▸ **stopServer**(): `void`

Stops the server

#### Returns

`void`

#### Defined in

[lib/icloud/mfa-server/mfa-server.ts:78](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/mfa-server/mfa-server.ts#L78)
