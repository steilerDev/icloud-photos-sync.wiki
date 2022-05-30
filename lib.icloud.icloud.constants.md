# Module: lib/icloud/icloud.constants

## Table of contents

### Enumerations

- [AUTH\_RESPONSE\_HEADER](../wiki/lib.icloud.icloud.constants.AUTH_RESPONSE_HEADER)
- [EVENTS](../wiki/lib.icloud.icloud.constants.EVENTS)

### Variables

- [CLIENT\_ID](../wiki/lib.icloud.icloud.constants#client_id)
- [CLIENT\_INFO](../wiki/lib.icloud.icloud.constants#client_info)
- [DEFAULT\_AUTH\_HEADER](../wiki/lib.icloud.icloud.constants#default_auth_header)
- [DEFAULT\_HEADER](../wiki/lib.icloud.icloud.constants#default_header)
- [ENPOINT](../wiki/lib.icloud.icloud.constants#enpoint)
- [URL](../wiki/lib.icloud.icloud.constants#url)
- [USER\_AGENT](../wiki/lib.icloud.icloud.constants#user_agent)

## Variables

### CLIENT\_ID

• `Const` **CLIENT\_ID**: ``"d39ba9916b7251055b22c7f910e2ea796ee65e98b2ddecea8f5dde8d9d1a815d"``

File holding constant values for the iCloud class

#### Defined in

[icloud/icloud.constants.ts:5](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.constants.ts#L5)

___

### CLIENT\_INFO

• `Const` **CLIENT\_INFO**: `string`

#### Defined in

[icloud/icloud.constants.ts:7](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.constants.ts#L7)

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

[icloud/icloud.constants.ts:18](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.constants.ts#L18)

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

[icloud/icloud.constants.ts:37](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.constants.ts#L37)

___

### ENPOINT

• `Const` **ENPOINT**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `AUTH` | { `BASE`: `string` ; `PATH`: { `MFA`: `string` ; `SIGNIN`: `string` ; `TRUST`: `string`  }  } |
| `AUTH.BASE` | `string` |
| `AUTH.PATH` | { `MFA`: `string` ; `SIGNIN`: `string` ; `TRUST`: `string`  } |
| `AUTH.PATH.MFA` | `string` |
| `AUTH.PATH.SIGNIN` | `string` |
| `AUTH.PATH.TRUST` | `string` |
| `SETUP` | { `BASE`: `string` ; `PATH`: { `ACCOUNT`: `string`  }  } |
| `SETUP.BASE` | `string` |
| `SETUP.PATH` | { `ACCOUNT`: `string`  } |
| `SETUP.PATH.ACCOUNT` | `string` |

#### Defined in

[icloud/icloud.constants.ts:64](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.constants.ts#L64)

___

### URL

• `Const` **URL**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `MFA` | `string` |
| `SETUP` | `string` |
| `SIGNIN` | `string` |
| `TRUST` | `string` |

#### Defined in

[icloud/icloud.constants.ts:81](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.constants.ts#L81)

___

### USER\_AGENT

• `Const` **USER\_AGENT**: ``"Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:97.0) Gecko/20100101 Firefox/97.0"``

#### Defined in

[icloud/icloud.constants.ts:6](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.constants.ts#L6)
