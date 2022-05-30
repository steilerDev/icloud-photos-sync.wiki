# Class: iCloudAuth

[lib/icloud/icloud.auth](../wiki/lib.icloud.icloud.auth).iCloudAuth

## Table of contents

### Constructors

- [constructor](../wiki/lib.icloud.icloud.auth.iCloudAuth#constructor)

### Properties

- [iCloudAccountSecrets](../wiki/lib.icloud.icloud.auth.iCloudAuth#icloudaccountsecrets)
- [iCloudAccountTokens](../wiki/lib.icloud.icloud.auth.iCloudAuth#icloudaccounttokens)
- [iCloudAuthSecrets](../wiki/lib.icloud.icloud.auth.iCloudAuth#icloudauthsecrets)
- [iCloudCookies](../wiki/lib.icloud.icloud.auth.iCloudAuth#icloudcookies)
- [iCloudPhotosAccount](../wiki/lib.icloud.icloud.auth.iCloudAuth#icloudphotosaccount)
- [logger](../wiki/lib.icloud.icloud.auth.iCloudAuth#logger)

### Methods

- [getCookiesHeaderString](../wiki/lib.icloud.icloud.auth.iCloudAuth#getcookiesheaderstring)
- [getMFAHeaders](../wiki/lib.icloud.icloud.auth.iCloudAuth#getmfaheaders)
- [getPhotosHeader](../wiki/lib.icloud.icloud.auth.iCloudAuth#getphotosheader)
- [getSetupData](../wiki/lib.icloud.icloud.auth.iCloudAuth#getsetupdata)
- [processAccountTokens](../wiki/lib.icloud.icloud.auth.iCloudAuth#processaccounttokens)
- [processAuthSecrets](../wiki/lib.icloud.icloud.auth.iCloudAuth#processauthsecrets)
- [processCloudSetupResponse](../wiki/lib.icloud.icloud.auth.iCloudAuth#processcloudsetupresponse)
- [processPhotosSetupResponse](../wiki/lib.icloud.icloud.auth.iCloudAuth#processphotossetupresponse)
- [validateAccountSecrets](../wiki/lib.icloud.icloud.auth.iCloudAuth#validateaccountsecrets)
- [validateAccountTokens](../wiki/lib.icloud.icloud.auth.iCloudAuth#validateaccounttokens)
- [validateAuthSecrets](../wiki/lib.icloud.icloud.auth.iCloudAuth#validateauthsecrets)
- [validateCloudCookies](../wiki/lib.icloud.icloud.auth.iCloudAuth#validatecloudcookies)
- [validatePhotosAccount](../wiki/lib.icloud.icloud.auth.iCloudAuth#validatephotosaccount)

## Constructors

### constructor

• **new iCloudAuth**(`username`, `password`, `trustToken?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `username` | `string` |
| `password` | `string` |
| `trustToken?` | `string` |

#### Defined in

[icloud/icloud.auth.ts:86](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.auth.ts#L86)

## Properties

### iCloudAccountSecrets

• **iCloudAccountSecrets**: [`AccountSecrets`](../wiki/lib.icloud.icloud.auth.AccountSecrets) = `{}`

General Account secrets

#### Defined in

[icloud/icloud.auth.ts:79](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.auth.ts#L79)

___

### iCloudAccountTokens

• **iCloudAccountTokens**: [`AccountTokens`](../wiki/lib.icloud.icloud.auth.AccountTokens) = `{}`

Account tokens

#### Defined in

[icloud/icloud.auth.ts:74](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.auth.ts#L74)

___

### iCloudAuthSecrets

• **iCloudAuthSecrets**: [`AuthSecrets`](../wiki/lib.icloud.icloud.auth.AuthSecrets) = `{}`

Secrets required during authentication process

#### Defined in

[icloud/icloud.auth.ts:69](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.auth.ts#L69)

___

### iCloudCookies

• **iCloudCookies**: `Cookie`[] = `[]`

Cookies required to access iCloud services

#### Defined in

[icloud/icloud.auth.ts:64](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.auth.ts#L64)

___

### iCloudPhotosAccount

• **iCloudPhotosAccount**: [`PhotosAccount`](../wiki/lib.icloud.icloud.auth.PhotosAccount) = `{}`

Relevant account information for iCloud Photos Service

#### Defined in

[icloud/icloud.auth.ts:84](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.auth.ts#L84)

___

### logger

• **logger**: `Logger`

#### Defined in

[icloud/icloud.auth.ts:59](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.auth.ts#L59)

## Methods

### getCookiesHeaderString

▸ **getCookiesHeaderString**(): `string`

Builds the cookie header string for future requests

#### Returns

`string`

The cookie header string or an empty string (if cookies are not available)

#### Defined in

[icloud/icloud.auth.ts:189](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.auth.ts#L189)

___

### getMFAHeaders

▸ **getMFAHeaders**(): `any`

Headers required for MFA authentication flow (Enter 2-FA + get tokens)

#### Returns

`any`

#### Defined in

[icloud/icloud.auth.ts:122](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.auth.ts#L122)

___

### getPhotosHeader

▸ **getPhotosHeader**(): `any`

#### Returns

`any`

A fully authenticated header, to be used with the iCloud Photos Service

#### Defined in

[icloud/icloud.auth.ts:179](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.auth.ts#L179)

___

### getSetupData

▸ **getSetupData**(): `any`

#### Returns

`any`

Data required for iCloud setup request

#### Defined in

[icloud/icloud.auth.ts:145](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.auth.ts#L145)

___

### processAccountTokens

▸ **processAccountTokens**(`response`): `boolean`

Processing the response from acquiring the necessary trust tokens

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `response` | `AxiosResponse`<`any`, `any`\> | The response from the trust token endpoint |

#### Returns

`boolean`

#### Defined in

[icloud/icloud.auth.ts:134](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.auth.ts#L134)

___

### processAuthSecrets

▸ **processAuthSecrets**(`response`): `boolean`

Processing the response from the initial authentication request and populating the AuthSecret object
Trying to extract X-Apple-Session-Token, scnt Header and aasp Cookie

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `response` | `AxiosResponse`<`any`, `any`\> | The response from the initial authentication request |

#### Returns

`boolean`

#### Defined in

[icloud/icloud.auth.ts:97](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.auth.ts#L97)

___

### processCloudSetupResponse

▸ **processCloudSetupResponse**(`response`): `boolean`

Parses the iCloud setup response in order to acquire necessary secrets for further requests

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `response` | `AxiosResponse`<`any`, `any`\> | The succesfull response during iCloud Setup |

#### Returns

`boolean`

True if successful processing, false otherwise

#### Defined in

[icloud/icloud.auth.ts:157](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.auth.ts#L157)

___

### processPhotosSetupResponse

▸ **processPhotosSetupResponse**(`response`): `boolean`

Processing setup response to acquire PhotosAccount

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `response` | `AxiosResponse`<`any`, `any`\> | The Photos Setup response |

#### Returns

`boolean`

#### Defined in

[icloud/icloud.auth.ts:211](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.auth.ts#L211)

___

### validateAccountSecrets

▸ **validateAccountSecrets**(): `boolean`

Validates that the objects holds all account secrets

#### Returns

`boolean`

#### Defined in

[icloud/icloud.auth.ts:246](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.auth.ts#L246)

___

### validateAccountTokens

▸ **validateAccountTokens**(): `boolean`

#### Returns

`boolean`

#### Defined in

[icloud/icloud.auth.ts:257](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.auth.ts#L257)

___

### validateAuthSecrets

▸ **validateAuthSecrets**(): `boolean`

#### Returns

`boolean`

#### Defined in

[icloud/icloud.auth.ts:251](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.auth.ts#L251)

___

### validateCloudCookies

▸ **validateCloudCookies**(): `boolean`

Validates that the object is in a authenticated iCloud state

#### Returns

`boolean`

true if there are cookies stored and they are valid

#### Defined in

[icloud/icloud.auth.ts:224](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.auth.ts#L224)

___

### validatePhotosAccount

▸ **validatePhotosAccount**(): `boolean`

Validates that the object holds all information required to perform actions against the photos service

#### Returns

`boolean`

#### Defined in

[icloud/icloud.auth.ts:234](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud.auth.ts#L234)
