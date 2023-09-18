# Module: lib/resources/network-types

## Table of contents

### Type Aliases

- [PhotosSetupResponse](../wiki/lib.resources.network-types#photossetupresponse)
- [ResendMFADeviceResponse](../wiki/lib.resources.network-types#resendmfadeviceresponse)
- [ResendMFAPhoneResponse](../wiki/lib.resources.network-types#resendmfaphoneresponse)
- [SetupResponse](../wiki/lib.resources.network-types#setupresponse)
- [SigninResponse](../wiki/lib.resources.network-types#signinresponse)
- [TrustResponse](../wiki/lib.resources.network-types#trustresponse)

### Variables

- [CLIENT\_ID](../wiki/lib.resources.network-types#client_id)
- [CLIENT\_INFO](../wiki/lib.resources.network-types#client_info)
- [COOKIE\_KEYS](../wiki/lib.resources.network-types#cookie_keys)
- [ENDPOINTS](../wiki/lib.resources.network-types#endpoints)
- [HEADER\_KEYS](../wiki/lib.resources.network-types#header_keys)
- [USER\_AGENT](../wiki/lib.resources.network-types#user_agent)

## Type Aliases

### PhotosSetupResponse

Ƭ **PhotosSetupResponse**: `Object`

The expected response format for the photos setup request

#### Type declaration

| Name | Type |
| :------ | :------ |
| `data` | { `moreComing`: ``false`` ; `syncToken`: `string` ; `zones`: `PhotosSetupResponseZone`[]  } |
| `data.moreComing` | ``false`` |
| `data.syncToken` | `string` |
| `data.zones` | `PhotosSetupResponseZone`[] |

#### Defined in

[lib/resources/network-types.ts:279](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/network-types.ts#L279)

___

### ResendMFADeviceResponse

Ƭ **ResendMFADeviceResponse**: `Object`

The expected response format for the MFA resend request on a trusted device

**`See`**

[DEVICE_RESEND](../wiki/lib.resources.network-types#device_resend)

#### Type declaration

| Name | Type |
| :------ | :------ |
| `data` | { `phoneNumberVerification`: `PhoneNumberVerification` ; `securityCode`: `SecurityCodeFormat` ; `trustedDeviceCount`: `number`  } |
| `data.phoneNumberVerification` | `PhoneNumberVerification` |
| `data.securityCode` | `SecurityCodeFormat` |
| `data.trustedDeviceCount` | `number` |

#### Defined in

[lib/resources/network-types.ts:138](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/network-types.ts#L138)

___

### ResendMFAPhoneResponse

Ƭ **ResendMFAPhoneResponse**: `Object`

The expected response format for the MFA resend request on a trusted phone number

**`See`**

[PHONE_RESEND](../wiki/lib.resources.network-types#phone_resend)

#### Type declaration

| Name | Type |
| :------ | :------ |
| `data` | `PhoneNumberVerification` |

#### Defined in

[lib/resources/network-types.ts:160](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/network-types.ts#L160)

___

### SetupResponse

Ƭ **SetupResponse**: `Object`

The expected response format for the account setup request

**`See`**

[ACCOUNT](../wiki/lib.resources.network-types#account)

#### Type declaration

| Name | Type |
| :------ | :------ |
| `data` | { `dsInfo`: { `isWebAccessAllowed`: ``true``  } ; `webservices`: { `ckdatabasews`: { `status`: ``"active"`` ; `url`: `string`  }  }  } |
| `data.dsInfo` | { `isWebAccessAllowed`: ``true``  } |
| `data.dsInfo.isWebAccessAllowed` | ``true`` |
| `data.webservices` | { `ckdatabasews`: { `status`: ``"active"`` ; `url`: `string`  }  } |
| `data.webservices.ckdatabasews` | { `status`: ``"active"`` ; `url`: `string`  } |
| `data.webservices.ckdatabasews.status` | ``"active"`` |
| `data.webservices.ckdatabasews.url` | `string` |
| `headers` | { `set-cookie`: `string`[]  } |
| `headers.set-cookie` | `string`[] |

#### Defined in

[lib/resources/network-types.ts:240](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/network-types.ts#L240)

___

### SigninResponse

Ƭ **SigninResponse**: `Object`

The expected response format for the signin request

**`See`**

[SIGNIN](../wiki/lib.resources.network-types#signin)

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | { `authType`: ``"hsa2"``  } | Data should be irrelevant for this one |
| `data.authType` | ``"hsa2"`` | - |
| `headers` | { `scnt`: `string` ; `set-cookie`: `string`[] ; `x-apple-session-token`: `string`  } | - |
| `headers.scnt` | `string` | Scnt token - required to keep track of MFA request 1 |
| `headers.set-cookie` | `string`[] | Should hold the 'aasp' cookie 1 |
| `headers.x-apple-session-token` | `string` | Session secret - required to keep track of MFA request 1 |

#### Defined in

[lib/resources/network-types.ts:108](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/network-types.ts#L108)

___

### TrustResponse

Ƭ **TrustResponse**: `Object`

The expected response format for the device trust request

**`See`**

[TRUST](../wiki/lib.resources.network-types#trust)

#### Type declaration

| Name | Type |
| :------ | :------ |
| `headers` | { `x-apple-session-token`: `string` ; `x-apple-twosv-trust-token`: `string`  } |
| `headers.x-apple-session-token` | `string` |
| `headers.x-apple-twosv-trust-token` | `string` |

#### Defined in

[lib/resources/network-types.ts:221](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/network-types.ts#L221)

## Variables

### CLIENT\_ID

• `Const` **CLIENT\_ID**: ``"d39ba9916b7251055b22c7f910e2ea796ee65e98b2ddecea8f5dde8d9d1a815d"``

Hard coded client id, extracted from previous requests

#### Defined in

[lib/resources/network-types.ts:10](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/network-types.ts#L10)

___

### CLIENT\_INFO

• `Const` **CLIENT\_INFO**: `string`

Client information shared with the iCloud backend based on the user agent

#### Defined in

[lib/resources/network-types.ts:20](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/network-types.ts#L20)

___

### COOKIE\_KEYS

• `Const` **COOKIE\_KEYS**: `Object`

Keys for dynamic cookie values

#### Type declaration

| Name | Type |
| :------ | :------ |
| `AASP` | `string` |
| `X_APPLE` | `string` |

#### Defined in

[lib/resources/network-types.ts:40](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/network-types.ts#L40)

___

### ENDPOINTS

• `Const` **ENDPOINTS**: `Object`

List of endpoints used in this application

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `AUTH` | { `BASE`: `string` ; `PATH`: { `MFA`: { `DEVICE_ENTER`: `string` ; `DEVICE_RESEND`: `string` ; `PHONE_ENTER`: `string` ; `PHONE_RESEND`: `string`  } ; `SIGNIN`: `string` ; `TRUST`: `string`  }  } | Authentication endpoints needed to acquire the session secret and two trust token |
| `AUTH.BASE` | `string` | - |
| `AUTH.PATH` | { `MFA`: { `DEVICE_ENTER`: `string` ; `DEVICE_RESEND`: `string` ; `PHONE_ENTER`: `string` ; `PHONE_RESEND`: `string`  } ; `SIGNIN`: `string` ; `TRUST`: `string`  } | - |
| `AUTH.PATH.MFA` | { `DEVICE_ENTER`: `string` ; `DEVICE_RESEND`: `string` ; `PHONE_ENTER`: `string` ; `PHONE_RESEND`: `string`  } | - |
| `AUTH.PATH.MFA.DEVICE_ENTER` | `string` | - |
| `AUTH.PATH.MFA.DEVICE_RESEND` | `string` | - |
| `AUTH.PATH.MFA.PHONE_ENTER` | `string` | - |
| `AUTH.PATH.MFA.PHONE_RESEND` | `string` | - |
| `AUTH.PATH.SIGNIN` | `string` | - |
| `AUTH.PATH.TRUST` | `string` | - |
| `PHOTOS` | { `BASE_PATH`: `string` ; `PATH`: { `MODIFY`: `string` ; `QUERY`: `string` ; `ZONES`: `string`  }  } | Photos endpoints needed to access the photos library |
| `PHOTOS.BASE_PATH` | `string` | Base URL for photos requests is dynamic - the path is static |
| `PHOTOS.PATH` | { `MODIFY`: `string` ; `QUERY`: `string` ; `ZONES`: `string`  } | - |
| `PHOTOS.PATH.MODIFY` | `string` | - |
| `PHOTOS.PATH.QUERY` | `string` | - |
| `PHOTOS.PATH.ZONES` | `string` | - |
| `SETUP` | { `BASE`: `string` ; `PATH`: { `ACCOUNT`: `string`  }  } | Setup endpoints needed to acquire cookies and Photos URL |
| `SETUP.BASE` | `string` | - |
| `SETUP.PATH` | { `ACCOUNT`: `string`  } | - |
| `SETUP.PATH.ACCOUNT` | `string` | - |

#### Defined in

[lib/resources/network-types.ts:48](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/network-types.ts#L48)

___

### HEADER\_KEYS

• `Const` **HEADER\_KEYS**: `Object`

Keys for dynamic header values

#### Type declaration

| Name | Type |
| :------ | :------ |
| `COOKIE` | `string` |
| `SCNT` | `string` |
| `SESSION_ID` | `string` |

#### Defined in

[lib/resources/network-types.ts:31](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/network-types.ts#L31)

___

### USER\_AGENT

• `Const` **USER\_AGENT**: ``"Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:97.0) Gecko/20100101 Firefox/97.0"``

User Agent this CLI is using. Emulating a Firefox Browser

#### Defined in

[lib/resources/network-types.ts:15](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/network-types.ts#L15)
