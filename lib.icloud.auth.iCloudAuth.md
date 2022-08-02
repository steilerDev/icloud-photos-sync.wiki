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

• **new iCloudAuth**(`username`, `password`, `appDataDir`)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `username` | `string` | The AppleID username |
| `password` | `string` | The AppleID password |
| `appDataDir` | `string` | The directory to store authentication tokens for future re-authentication without MFA |

#### Defined in

[lib/icloud/auth.ts:112](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L112)

## Properties

### iCloudAccountSecrets

• **iCloudAccountSecrets**: [`AccountSecrets`](../wiki/lib.icloud.auth.AccountSecrets) = `{}`

General Account secrets

#### Defined in

[lib/icloud/auth.ts:94](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L94)

___

### iCloudAccountTokens

• **iCloudAccountTokens**: [`AccountTokens`](../wiki/lib.icloud.auth.AccountTokens) = `{}`

Account tokens

#### Defined in

[lib/icloud/auth.ts:89](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L89)

___

### iCloudAuthSecrets

• **iCloudAuthSecrets**: [`AuthSecrets`](../wiki/lib.icloud.auth.AuthSecrets) = `{}`

Secrets required during authentication process

#### Defined in

[lib/icloud/auth.ts:84](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L84)

___

### iCloudCookies

• **iCloudCookies**: `Cookie`[] = `[]`

Cookies required to access iCloud services

#### Defined in

[lib/icloud/auth.ts:79](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L79)

___

### iCloudPhotosAccount

• **iCloudPhotosAccount**: [`PhotosAccount`](../wiki/lib.icloud.auth.PhotosAccount) = `{}`

Relevant account information for iCloud Photos Service

#### Defined in

[lib/icloud/auth.ts:99](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L99)

___

### logger

• `Private` **logger**: `Logger`

Default logger for this class

#### Defined in

[lib/icloud/auth.ts:74](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L74)

___

### trustTokenFile

• **trustTokenFile**: `string`

File path to the location, where the trust token is persisted on disk to circumvent future MFA requests

#### Defined in

[lib/icloud/auth.ts:104](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L104)

## Methods

### getCookiesHeaderString

▸ **getCookiesHeaderString**(): `string`

Builds the cookie header string for future requests

#### Returns

`string`

The cookie header string or an empty string (if cookies are not available)

#### Defined in

[lib/icloud/auth.ts:254](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L254)

___

### getMFAHeaders

▸ **getMFAHeaders**(): `any`

Headers required for MFA authentication flow (Enter 2-FA + get tokens)

#### Returns

`any`

The header object for the request

#### Defined in

[lib/icloud/auth.ts:184](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L184)

___

### getPhotosHeader

▸ **getPhotosHeader**(): `any`

#### Returns

`any`

A fully authenticated header, to be used with the iCloud Photos Service

#### Defined in

[lib/icloud/auth.ts:244](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L244)

___

### getSetupData

▸ **getSetupData**(): `any`

#### Returns

`any`

Data required for iCloud setup request

#### Defined in

[lib/icloud/auth.ts:209](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L209)

___

### loadTrustToken

▸ **loadTrustToken**(): `void`

Tries loading the trust token from disk. Loading is done synchronously in order to avoid race conditions, where authentication is attempted before token is loaded

#### Returns

`void`

#### Defined in

[lib/icloud/auth.ts:125](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L125)

___

### processAccountTokens

▸ **processAccountTokens**(`response`): `boolean`

Processing the response from acquiring the necessary trust tokens. This method is automatically storing the trust token on disk

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `response` | `AxiosResponse`<`any`, `any`\> | The response from the trust token endpoint |

#### Returns

`boolean`

True if acquied account tokens were sucesfully validated

#### Defined in

[lib/icloud/auth.ts:197](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L197)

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

[lib/icloud/auth.ts:159](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L159)

___

### processCloudSetupResponse

▸ **processCloudSetupResponse**(`response`): `boolean`

Parses the iCloud setup response in order to acquire necessary secrets for further requests

**`Returns`**

True if successful processing, false otherwise

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `response` | `AxiosResponse`<`any`, `any`\> | The succesfull response during iCloud Setup |

#### Returns

`boolean`

#### Defined in

[lib/icloud/auth.ts:221](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L221)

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

[lib/icloud/auth.ts:276](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L276)

___

### storeTrustToken

▸ **storeTrustToken**(): `void`

Tries to write the trust token to disk

#### Returns

`void`

#### Defined in

[lib/icloud/auth.ts:139](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L139)

___

### validateAccountSecrets

▸ **validateAccountSecrets**(): `boolean`

Validates that the objects holds all account secrets

#### Returns

`boolean`

True if acount secrets are present

#### Defined in

[lib/icloud/auth.ts:311](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L311)

___

### validateAccountTokens

▸ **validateAccountTokens**(): `boolean`

Validates the account tokens

#### Returns

`boolean`

True if account tokens are present

#### Defined in

[lib/icloud/auth.ts:330](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L330)

___

### validateAuthSecrets

▸ **validateAuthSecrets**(): `boolean`

Validates the authentication secrets

#### Returns

`boolean`

True if authentication secrets are present

#### Defined in

[lib/icloud/auth.ts:320](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L320)

___

### validateCloudCookies

▸ **validateCloudCookies**(): `boolean`

Validates that the object is in a authenticated iCloud state

**`Returns`**

true if there are cookies stored and they are valid

#### Returns

`boolean`

#### Defined in

[lib/icloud/auth.ts:289](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L289)

___

### validatePhotosAccount

▸ **validatePhotosAccount**(): `boolean`

Validates that the object holds all information required to perform actions against the photos service

#### Returns

`boolean`

#### Defined in

[lib/icloud/auth.ts:299](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L299)
