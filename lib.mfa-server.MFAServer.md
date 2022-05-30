# Class: MFAServer

[lib/mfa-server](../wiki/lib.mfa-server).MFAServer

This objects starts a server, that will listen to incoming MFA codes and other MFA related commands

## Table of contents

### Constructors

- [constructor](../wiki/lib.mfa-server.MFAServer#constructor)

### Properties

- [iCloud](../wiki/lib.mfa-server.MFAServer#icloud)
- [logger](../wiki/lib.mfa-server.MFAServer#logger)
- [port](../wiki/lib.mfa-server.MFAServer#port)
- [server](../wiki/lib.mfa-server.MFAServer#server)

### Methods

- [handleRequest](../wiki/lib.mfa-server.MFAServer#handlerequest)
- [startServer](../wiki/lib.mfa-server.MFAServer#startserver)
- [stopServer](../wiki/lib.mfa-server.MFAServer#stopserver)

## Constructors

### constructor

• **new MFAServer**(`port`, `iCloud`)

Creates the server object

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `port` | `number` | The port to listen on |
| `iCloud` | [`iCloud`](../wiki/lib.icloud.icloud.iCloud) | The parent object currently performing authentication |

#### Defined in

[mfa-server.ts:34](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/mfa-server.ts#L34)

## Properties

### iCloud

• **iCloud**: [`iCloud`](../wiki/lib.icloud.icloud.iCloud)

Link to parent object

#### Defined in

[mfa-server.ts:20](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/mfa-server.ts#L20)

___

### logger

• **logger**: `Logger`

#### Defined in

[mfa-server.ts:27](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/mfa-server.ts#L27)

___

### port

• **port**: `number`

Port to start server on

#### Defined in

[mfa-server.ts:25](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/mfa-server.ts#L25)

___

### server

• **server**: `Server`

The server object

#### Defined in

[mfa-server.ts:15](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/mfa-server.ts#L15)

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

[mfa-server.ts:61](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/mfa-server.ts#L61)

___

### startServer

▸ **startServer**(): `void`

Starts the server and listens for incoming requests to perform MFA actions

#### Returns

`void`

#### Defined in

[mfa-server.ts:42](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/mfa-server.ts#L42)

___

### stopServer

▸ **stopServer**(): `void`

Stops the server

#### Returns

`void`

#### Defined in

[mfa-server.ts:82](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/mfa-server.ts#L82)
