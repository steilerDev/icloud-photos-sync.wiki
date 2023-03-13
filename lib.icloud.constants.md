# Module: lib/icloud/constants

## Table of contents

### Enumerations

- [AUTH\_RESPONSE\_HEADER](../wiki/lib.icloud.constants.AUTH_RESPONSE_HEADER)
- [EVENTS](../wiki/lib.icloud.constants.EVENTS)

### Variables

- [CLIENT\_ID](../wiki/lib.icloud.constants#client_id)
- [CLIENT\_INFO](../wiki/lib.icloud.constants#client_info)
- [DEFAULT\_AUTH\_HEADER](../wiki/lib.icloud.constants#default_auth_header)
- [DEFAULT\_HEADER](../wiki/lib.icloud.constants#default_header)
- [ENPOINT](../wiki/lib.icloud.constants#enpoint)
- [TRUST\_TOKEN\_FILE\_ENCODING](../wiki/lib.icloud.constants#trust_token_file_encoding)
- [TRUST\_TOKEN\_FILE\_NAME](../wiki/lib.icloud.constants#trust_token_file_name)
- [URL](../wiki/lib.icloud.constants#url)
- [USER\_AGENT](../wiki/lib.icloud.constants#user_agent)

## Variables

### CLIENT\_ID

• `Const` **CLIENT\_ID**: ``"d39ba9916b7251055b22c7f910e2ea796ee65e98b2ddecea8f5dde8d9d1a815d"``

Hard coded client id, extracted from previous requests

#### Defined in

[src/lib/icloud/constants.ts:8](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/constants.ts#L8)

___

### CLIENT\_INFO

• `Const` **CLIENT\_INFO**: `string`

Client information shared with the iCloud backend

#### Defined in

[src/lib/icloud/constants.ts:16](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/constants.ts#L16)

___

### DEFAULT\_AUTH\_HEADER

• `Const` **DEFAULT\_AUTH\_HEADER**: `Object`

Header used for authentication flow

#### Type declaration

| Name | Type |
| :------ | :------ |
| `Accept` | `string` |
| `Accept-Encoding` | `string` |
| `Connection` | `string` |
| `Content-Type` | `string` |
| `Origin` | `string` |
| `Referer` | `string` |
| `User-Agent` | `string` |
| `X-Apple-I-FD-Client-Info` | `string` |
| `X-Apple-OAuth-Client-Id` | `string` |
| `X-Apple-OAuth-Client-Type` | `string` |
| `X-Apple-OAuth-Response-Mode` | `string` |
| `X-Apple-OAuth-Response-Type` | `string` |
| `X-Apple-Widget-Key` | `string` |

#### Defined in

[src/lib/icloud/constants.ts:27](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/constants.ts#L27)

___

### DEFAULT\_HEADER

• `Const` **DEFAULT\_HEADER**: `Object`

Default header for most iCloud requests

#### Type declaration

| Name | Type |
| :------ | :------ |
| `Accept` | `string` |
| `Content-Type` | `string` |
| `Origin` | `string` |
| `User-Agent` | `string` |

#### Defined in

[src/lib/icloud/constants.ts:46](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/constants.ts#L46)

___

### ENPOINT

• `Const` **ENPOINT**: `Object`

List of endpoints, required by the iCloud class

#### Type declaration

| Name | Type |
| :------ | :------ |
| `AUTH` | { `BASE`: `string` ; `PATH`: { `MFA`: { `DEVICE`: `string` ; `PHONE`: `string`  } ; `SIGNIN`: `string` ; `TRUST`: `string`  }  } |
| `AUTH.BASE` | `string` |
| `AUTH.PATH` | { `MFA`: { `DEVICE`: `string` ; `PHONE`: `string`  } ; `SIGNIN`: `string` ; `TRUST`: `string`  } |
| `AUTH.PATH.MFA` | { `DEVICE`: `string` ; `PHONE`: `string`  } |
| `AUTH.PATH.MFA.DEVICE` | `string` |
| `AUTH.PATH.MFA.PHONE` | `string` |
| `AUTH.PATH.SIGNIN` | `string` |
| `AUTH.PATH.TRUST` | `string` |
| `SETUP` | { `BASE`: `string` ; `PATH`: { `ACCOUNT`: `string`  }  } |
| `SETUP.BASE` | `string` |
| `SETUP.PATH` | { `ACCOUNT`: `string`  } |
| `SETUP.PATH.ACCOUNT` | `string` |

#### Defined in

[src/lib/icloud/constants.ts:81](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/constants.ts#L81)

___

### TRUST\_TOKEN\_FILE\_ENCODING

• `Const` **TRUST\_TOKEN\_FILE\_ENCODING**: ``"utf8"``

#### Defined in

[src/lib/icloud/constants.ts:118](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/constants.ts#L118)

___

### TRUST\_TOKEN\_FILE\_NAME

• `Const` **TRUST\_TOKEN\_FILE\_NAME**: ``".trust-token.icloud"``

Filename of persistent trust token file

#### Defined in

[src/lib/icloud/constants.ts:117](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/constants.ts#L117)

___

### URL

• `Const` **URL**: `Object`

Pre-composing URLs, required by iCloud class

#### Type declaration

| Name | Type |
| :------ | :------ |
| `MFA_DEVICE` | `string` |
| `MFA_DEVICE_ENTER` | `string` |
| `MFA_PHONE` | `string` |
| `MFA_PHONE_ENTER` | `string` |
| `SETUP` | `string` |
| `SIGNIN` | `string` |
| `TRUST` | `string` |

#### Defined in

[src/lib/icloud/constants.ts:104](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/constants.ts#L104)

___

### USER\_AGENT

• `Const` **USER\_AGENT**: ``"Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:97.0) Gecko/20100101 Firefox/97.0"``

User Agent this CLI is using. Emulating a Firefox Browser

#### Defined in

[src/lib/icloud/constants.ts:12](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/constants.ts#L12)
