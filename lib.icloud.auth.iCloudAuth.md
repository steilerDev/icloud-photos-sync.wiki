# Class: iCloudAuth

[lib/icloud/auth](../wiki/lib.icloud.auth).iCloudAuth

This class holds all iCloud related authentication information

## Table of contents

### Constructors

- [constructor](../wiki/lib.icloud.auth.iCloudAuth#constructor)

### Properties

- [iCloudAccountSecrets](../wiki/lib.icloud.auth.iCloudAuth#icloudaccountsecrets)
- [iCloudAccountTokens](../wiki/lib.icloud.auth.iCloudAuth#icloudaccounttokens)
- [iCloudAuthSecrets](../wiki/lib.icloud.auth.iCloudAuth#icloudauthsecrets)
- [iCloudCookies](../wiki/lib.icloud.auth.iCloudAuth#icloudcookies)
- [iCloudPhotosAccount](../wiki/lib.icloud.auth.iCloudAuth#icloudphotosaccount)
- [logger](../wiki/lib.icloud.auth.iCloudAuth#logger)
- [trustTokenFile](../wiki/lib.icloud.auth.iCloudAuth#trusttokenfile)

### Methods

- [getCookiesHeaderString](../wiki/lib.icloud.auth.iCloudAuth#getcookiesheaderstring)
- [getMFAHeaders](../wiki/lib.icloud.auth.iCloudAuth#getmfaheaders)
- [getPhotosHeader](../wiki/lib.icloud.auth.iCloudAuth#getphotosheader)
- [getSetupData](../wiki/lib.icloud.auth.iCloudAuth#getsetupdata)
- [loadTrustToken](../wiki/lib.icloud.auth.iCloudAuth#loadtrusttoken)
- [processAccountTokens](../wiki/lib.icloud.auth.iCloudAuth#processaccounttokens)
- [processAuthSecrets](../wiki/lib.icloud.auth.iCloudAuth#processauthsecrets)
- [processCloudSetupResponse](../wiki/lib.icloud.auth.iCloudAuth#processcloudsetupresponse)
- [processPhotosSetupResponse](../wiki/lib.icloud.auth.iCloudAuth#processphotossetupresponse)
- [storeTrustToken](../wiki/lib.icloud.auth.iCloudAuth#storetrusttoken)
- [validateAccountSecrets](../wiki/lib.icloud.auth.iCloudAuth#validateaccountsecrets)
- [validateAccountTokens](../wiki/lib.icloud.auth.iCloudAuth#validateaccounttokens)
- [validateAuthSecrets](../wiki/lib.icloud.auth.iCloudAuth#validateauthsecrets)
- [validateCloudCookies](../wiki/lib.icloud.auth.iCloudAuth#validatecloudcookies)
- [validatePhotosAccount](../wiki/lib.icloud.auth.iCloudAuth#validatephotosaccount)

## Constructors

### constructor

• **new iCloudAuth**(`username`, `password`, `trustToken`, `appDataDir`)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `username` | `string` | The AppleID username |
| `password` | `string` | The AppleID password |
| `trustToken` | `string` | The trust token in string format. Will take precedence over any stored file |
| `appDataDir` | `string` | The directory to store authentication tokens for future re-authentication without MFA |

#### Defined in

[src/lib/icloud/auth.ts:113](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/auth.ts#L113)

## Properties

### iCloudAccountSecrets

• **iCloudAccountSecrets**: [`AccountSecrets`](../wiki/lib.icloud.auth.AccountSecrets) = `{}`

General Account secrets

#### Defined in

[src/lib/icloud/auth.ts:94](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/auth.ts#L94)

___

### iCloudAccountTokens

• **iCloudAccountTokens**: [`AccountTokens`](../wiki/lib.icloud.auth.AccountTokens) = `{}`

Account tokens

#### Defined in

[src/lib/icloud/auth.ts:89](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/auth.ts#L89)

___

### iCloudAuthSecrets

• **iCloudAuthSecrets**: [`AuthSecrets`](../wiki/lib.icloud.auth.AuthSecrets) = `{}`

Secrets required during authentication process

#### Defined in

[src/lib/icloud/auth.ts:84](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/auth.ts#L84)

___

### iCloudCookies

• **iCloudCookies**: `Cookie`[] = `[]`

Cookies required to access iCloud services

#### Defined in

[src/lib/icloud/auth.ts:79](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/auth.ts#L79)

___

### iCloudPhotosAccount

• **iCloudPhotosAccount**: [`PhotosAccount`](../wiki/lib.icloud.auth.PhotosAccount) = `{}`

Relevant account information for iCloud Photos Service

#### Defined in

[src/lib/icloud/auth.ts:99](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/auth.ts#L99)

___

### logger

• `Private` **logger**: `Logger`

Default logger for this class

#### Defined in

[src/lib/icloud/auth.ts:74](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/auth.ts#L74)

___

### trustTokenFile

• **trustTokenFile**: `string`

File path to the location, where the trust token is persisted on disk to circumvent future MFA requests

#### Defined in

[src/lib/icloud/auth.ts:104](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/auth.ts#L104)

## Methods

### getCookiesHeaderString

▸ **getCookiesHeaderString**(): `string`

Builds the cookie header string for future requests

**`Throws`**

An iCloudAuthError in case the returned headers would be expired

#### Returns

`string`

The cookie header string or an empty string (if cookies are not available)

#### Defined in

[src/lib/icloud/auth.ts:277](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/auth.ts#L277)

___

### getMFAHeaders

▸ **getMFAHeaders**(): `any`

Headers required for MFA authentication flow (Enter 2-FA + get tokens)

#### Returns

`any`

The header object for the request

#### Defined in

[src/lib/icloud/auth.ts:196](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/auth.ts#L196)

___

### getPhotosHeader

▸ **getPhotosHeader**(): `any`

**`Throws`**

An iCloudAuthError in case the returned headers would be exprired

#### Returns

`any`

A fully authenticated header, to be used with the iCloud Photos Service

#### Defined in

[src/lib/icloud/auth.ts:266](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/auth.ts#L266)

___

### getSetupData

▸ **getSetupData**(): `any`

#### Returns

`any`

Data required for iCloud setup request

#### Defined in

[src/lib/icloud/auth.ts:222](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/auth.ts#L222)

___

### loadTrustToken

▸ **loadTrustToken**(): `void`

Tries loading the trust token from disk. Loading is done synchronously in order to avoid race conditions, where authentication is attempted before token is loaded

#### Returns

`void`

#### Defined in

[src/lib/icloud/auth.ts:130](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/auth.ts#L130)

___

### processAccountTokens

▸ **processAccountTokens**(`response`): `Promise`<`void`\>

Processing the response from acquiring the necessary trust tokens. This method is automatically storing the trust token on disk

**`Throws`**

A fatal error in case it failed

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `response` | `AxiosResponse`<`any`, `any`\> | The response from the trust token endpoint |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/lib/icloud/auth.ts:210](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/auth.ts#L210)

___

### processAuthSecrets

▸ **processAuthSecrets**(`response`): `void`

Processing the response from the initial authentication request and populating the AuthSecret object
Trying to extract X-Apple-Session-Token, scnt Header and aasp Cookie

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `response` | `AxiosResponse`<`any`, `any`\> | The response from the initial authentication request |

#### Returns

`void`

#### Defined in

[src/lib/icloud/auth.ts:170](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/auth.ts#L170)

___

### processCloudSetupResponse

▸ **processCloudSetupResponse**(`response`): `void`

Parses the iCloud setup response in order to acquire necessary secrets for further requests

**`Throws`**

An iCloudAuthError in case the response cannot be processed

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `response` | `AxiosResponse`<`any`, `any`\> | The successful response during iCloud Setup |

#### Returns

`void`

True if successful processing, false otherwise

#### Defined in

[src/lib/icloud/auth.ts:235](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/auth.ts#L235)

___

### processPhotosSetupResponse

▸ **processPhotosSetupResponse**(`response`): `void`

Processing setup response to acquire PhotosAccount

**`Throws`**

An iCloudAuthError in case the setup response cannot be processed

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `response` | `AxiosResponse`<`any`, `any`\> | The Photos Setup response |

#### Returns

`void`

#### Defined in

[src/lib/icloud/auth.ts:296](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/auth.ts#L296)

___

### storeTrustToken

▸ **storeTrustToken**(): `Promise`<`void`\>

Tries to write the trust token to disk

#### Returns

`Promise`<`void`\>

#### Defined in

[src/lib/icloud/auth.ts:145](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/auth.ts#L145)

___

### validateAccountSecrets

▸ **validateAccountSecrets**(): `void`

Validates that the objects holds all account secrets

**`Throws`**

An iCloudAuthError, if the account secrets cannot be validated

#### Returns

`void`

#### Defined in

[src/lib/icloud/auth.ts:360](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/auth.ts#L360)

___

### validateAccountTokens

▸ **validateAccountTokens**(): `void`

Validates the account tokens

**`Throws`**

An iCloudAuthError, if account tokens cannot be validated

#### Returns

`void`

#### Defined in

[src/lib/icloud/auth.ts:395](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/auth.ts#L395)

___

### validateAuthSecrets

▸ **validateAuthSecrets**(): `void`

Validates the authentication secrets

**`Throws`**

An iCloudAuthError, if authentication secrets cannot be validated

#### Returns

`void`

#### Defined in

[src/lib/icloud/auth.ts:374](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/auth.ts#L374)

___

### validateCloudCookies

▸ **validateCloudCookies**(): `void`

Validates that the object is in a authenticated iCloud state

**`Throws`**

An iCloudAuthError, if the cloud cookies are no longer valid

#### Returns

`void`

#### Defined in

[src/lib/icloud/auth.ts:308](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/auth.ts#L308)

___

### validatePhotosAccount

▸ **validatePhotosAccount**(): `void`

Validates that the object holds all information required to perform actions against the photos service

**`Throws`**

An iCloudAuthError, if the photos account cannot be validated

#### Returns

`void`

#### Defined in

[src/lib/icloud/auth.ts:333](https://github.com/steilerDev/icloud-photos-sync/blob/ea69a0e/app/src/lib/icloud/auth.ts#L333)
