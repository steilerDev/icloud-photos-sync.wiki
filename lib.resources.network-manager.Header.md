# Class: Header

[lib/resources/network-manager](../wiki/lib.resources.network-manager).Header

Object holding all necessary information for a specific header value, that needs to be reused across multiple requests

## Table of contents

### Constructors

- [constructor](../wiki/lib.resources.network-manager.Header#constructor)

### Properties

- [domain](../wiki/lib.resources.network-manager.Header#domain)
- [key](../wiki/lib.resources.network-manager.Header#key)
- [value](../wiki/lib.resources.network-manager.Header#value)

## Constructors

### constructor

• **new Header**(`domain`, `key`, `value`)

Creates a new header object

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `domain` | `string` | The domain the header should be applied to, or an empty string if it should be applied to all domains |
| `key` | `string` | The header key |
| `value` | `string` | The header value |

#### Defined in

[lib/resources/network-manager.ts:29](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L29)

## Properties

### domain

• **domain**: `string`

#### Defined in

[lib/resources/network-manager.ts:21](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L21)

___

### key

• **key**: `string`

#### Defined in

[lib/resources/network-manager.ts:19](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L19)

___

### value

• **value**: `string`

#### Defined in

[lib/resources/network-manager.ts:20](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L20)
