# Class: iCloudCrypto

[lib/icloud/icloud.crypto](../wiki/lib.icloud.icloud.crypto).iCloudCrypto

This class handles the GSA SRP protocol required for authentication

## Table of contents

### Constructors

- [constructor](../wiki/lib.icloud.icloud.crypto.iCloudCrypto#constructor)

### Properties

- [srp](../wiki/lib.icloud.icloud.crypto.iCloudCrypto#srp)
- [srpClient](../wiki/lib.icloud.icloud.crypto.iCloudCrypto#srpclient)

### Methods

- [derivePassword](../wiki/lib.icloud.icloud.crypto.iCloudCrypto#derivepassword)
- [getClientEphemeral](../wiki/lib.icloud.icloud.crypto.iCloudCrypto#getclientephemeral)
- [getProofValues](../wiki/lib.icloud.icloud.crypto.iCloudCrypto#getproofvalues)

## Constructors

### constructor

• **new iCloudCrypto**()

Creates a new crypto object and initiates the ephemeral values for this session

#### Defined in

[lib/icloud/icloud.crypto.ts:22](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/icloud.crypto.ts#L22)

## Properties

### srp

• **srp**: `Srp`

Access to the underlying js-srp library

#### Defined in

[lib/icloud/icloud.crypto.ts:17](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/icloud.crypto.ts#L17)

___

### srpClient

• **srpClient**: `Promise`<`Client`\>

A promise that will resolve to the srp client used for authentication

#### Defined in

[lib/icloud/icloud.crypto.ts:13](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/icloud.crypto.ts#L13)

## Methods

### derivePassword

▸ **derivePassword**(`protocol`, `salt`, `iterations`): `Promise`<`Uint8Array`\>

This function will use the PBKDF2 algorithm to derive the password key

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `protocol` | [`SRPProtocol`](../wiki/lib.resources.network-types#srpprotocol) | The protocol to use for hashing the password |
| `salt` | `string` | The salt value to use for password hashing as a base64 string |
| `iterations` | `number` | Number of iterations to use for key derivation |

#### Returns

`Promise`<`Uint8Array`\>

A Promise that will resolve to the derived password key

#### Defined in

[lib/icloud/icloud.crypto.ts:47](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/icloud.crypto.ts#L47)

___

### getClientEphemeral

▸ **getClientEphemeral**(): `Promise`<`string`\>

#### Returns

`Promise`<`string`\>

A Promise that will resolve to the clients's ephemeral challenge used in the SRP protocol, formatted as a base64 string

#### Defined in

[lib/icloud/icloud.crypto.ts:34](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/icloud.crypto.ts#L34)

___

### getProofValues

▸ **getProofValues**(`derivedPassword`, `serverPublicValue`, `salt`): `Promise`<[m1: string, m2: string]\>

Generates the proof values required for authentication

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `derivedPassword` | `Uint8Array` | The PBKDF2 derived password key |
| `serverPublicValue` | `string` | The public value shared by the server - base64 encoded string |
| `salt` | `string` | The salt value shared by the server - base64 encoded string |

#### Returns

`Promise`<[m1: string, m2: string]\>

A tuple containing the proof values m1 and m2, formatted as base64 strings

#### Defined in

[lib/icloud/icloud.crypto.ts:78](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/icloud/icloud.crypto.ts#L78)
