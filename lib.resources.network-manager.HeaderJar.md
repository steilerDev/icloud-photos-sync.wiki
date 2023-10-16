# Class: HeaderJar

[lib/resources/network-manager](../wiki/lib.resources.network-manager).HeaderJar

## Table of contents

### Constructors

- [constructor](../wiki/lib.resources.network-manager.HeaderJar#constructor)

### Properties

- [absoluteURLRegex](../wiki/lib.resources.network-manager.HeaderJar#absoluteurlregex)
- [cookies](../wiki/lib.resources.network-manager.HeaderJar#cookies)
- [headers](../wiki/lib.resources.network-manager.HeaderJar#headers)

### Methods

- [\_injectHeaders](../wiki/lib.resources.network-manager.HeaderJar#_injectheaders)
- [clearHeader](../wiki/lib.resources.network-manager.HeaderJar#clearheader)
- [isApplicable](../wiki/lib.resources.network-manager.HeaderJar#isapplicable)
- [isNotExpired](../wiki/lib.resources.network-manager.HeaderJar#isnotexpired)
- [setCookie](../wiki/lib.resources.network-manager.HeaderJar#setcookie)
- [setHeader](../wiki/lib.resources.network-manager.HeaderJar#setheader)

## Constructors

### constructor

• **new HeaderJar**(`axios`)

Creates a new header jar with static header values applied

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `axios` | `AxiosInstance` | The axios instance to apply the headers to |

#### Defined in

[lib/resources/network-manager.ts:56](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L56)

## Properties

### absoluteURLRegex

• **absoluteURLRegex**: `RegExp`

A regex to check if a URL is absolute:
^ - beginning of the string
(?: - beginning of a non-captured group
  [a-z+]+ - any character of 'a' to 'z' or "+" 1 or more times
  : - string (colon character)
)? - end of the non-captured group. Group appearing 0 or 1 times
// - string (two forward slash characters)
'i' - non case-sensitive flag

#### Defined in

[lib/resources/network-manager.ts:50](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L50)

___

### cookies

• **cookies**: `Map`<`string`, `Cookie`\>

#### Defined in

[lib/resources/network-manager.ts:38](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L38)

___

### headers

• **headers**: `Map`<`string`, [`Header`](../wiki/lib.resources.network-manager.Header)\>

#### Defined in

[lib/resources/network-manager.ts:37](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L37)

## Methods

### \_injectHeaders

▸ **_injectHeaders**(`config`): `InternalAxiosRequestConfig`<`any`\>

Injects the relevant headers and cookies into the request

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `config` | `InternalAxiosRequestConfig`<`any`\> | The request config |

#### Returns

`InternalAxiosRequestConfig`<`any`\>

An adjusted request config containing relevant cookies and headers

#### Defined in

[lib/resources/network-manager.ts:83](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L83)

___

### clearHeader

▸ **clearHeader**(`key`): `void`

Clearing a header from the header jar

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `key` | `string` | The key of the header to clear |

#### Returns

`void`

#### Defined in

[lib/resources/network-manager.ts:152](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L152)

___

### isApplicable

▸ **isApplicable**(`config`, `object`): `boolean`

Checks if a given object is applicable to the axios request. Takes URL and base URL into account

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `config` | `InternalAxiosRequestConfig`<`any`\> | The axios request config |
| `object` | `Cookie` \| [`Header`](../wiki/lib.resources.network-manager.Header) | The object to check |

#### Returns

`boolean`

True if the object is applicable to the request, false otherwise

#### Defined in

[lib/resources/network-manager.ts:127](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L127)

___

### isNotExpired

▸ **isNotExpired**(`cookie`): `boolean`

Checks metadata of the provided cookie to check if it's still valid

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cookie` | `Cookie` | The cookie to check |

#### Returns

`boolean`

False if expired, true otherwise

#### Defined in

[lib/resources/network-manager.ts:107](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L107)

___

### setCookie

▸ **setCookie**(`...cookie`): `void`

Sets a cookie object in the header jar - overwrites existing cookies with the same key

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...cookie` | (`string` \| `Cookie`)[] | The cookie to set |

#### Returns

`void`

#### Defined in

[lib/resources/network-manager.ts:160](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L160)

___

### setHeader

▸ **setHeader**(`...header`): `void`

Sets a header object in the header jar - overwrites existing headers with the same key

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...header` | [`Header`](../wiki/lib.resources.network-manager.Header)[] | The header to set |

#### Returns

`void`

#### Defined in

[lib/resources/network-manager.ts:142](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L142)
