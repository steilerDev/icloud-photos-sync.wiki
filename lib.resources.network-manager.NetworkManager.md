# Class: NetworkManager

[lib/resources/network-manager](../wiki/lib.resources.network-manager).NetworkManager

This class is responsible for keeping track of the shared network connection

## Table of contents

### Constructors

- [constructor](../wiki/lib.resources.network-manager.NetworkManager#constructor)

### Properties

- [\_axios](../wiki/lib.resources.network-manager.NetworkManager#_axios)
- [\_harTracker](../wiki/lib.resources.network-manager.NetworkManager#_hartracker)
- [\_headerJar](../wiki/lib.resources.network-manager.NetworkManager#_headerjar)
- [\_rateLimiter](../wiki/lib.resources.network-manager.NetworkManager#_ratelimiter)
- [\_streamingAxios](../wiki/lib.resources.network-manager.NetworkManager#_streamingaxios)
- [\_streamingCCYLimiter](../wiki/lib.resources.network-manager.NetworkManager#_streamingccylimiter)

### Accessors

- [photosUrl](../wiki/lib.resources.network-manager.NetworkManager#photosurl)
- [scnt](../wiki/lib.resources.network-manager.NetworkManager#scnt)
- [sessionId](../wiki/lib.resources.network-manager.NetworkManager#sessionid)
- [sessionToken](../wiki/lib.resources.network-manager.NetworkManager#sessiontoken)

### Methods

- [applyPCSResponse](../wiki/lib.resources.network-manager.NetworkManager#applypcsresponse)
- [applyPhotosSetupResponse](../wiki/lib.resources.network-manager.NetworkManager#applyphotossetupresponse)
- [applySetupResponse](../wiki/lib.resources.network-manager.NetworkManager#applysetupresponse)
- [applySigninResponse](../wiki/lib.resources.network-manager.NetworkManager#applysigninresponse)
- [applyTrustResponse](../wiki/lib.resources.network-manager.NetworkManager#applytrustresponse)
- [downloadData](../wiki/lib.resources.network-manager.NetworkManager#downloaddata)
- [get](../wiki/lib.resources.network-manager.NetworkManager#get)
- [iCloudRegionUrl](../wiki/lib.resources.network-manager.NetworkManager#icloudregionurl)
- [post](../wiki/lib.resources.network-manager.NetworkManager#post)
- [put](../wiki/lib.resources.network-manager.NetworkManager#put)
- [resetHarTracker](../wiki/lib.resources.network-manager.NetworkManager#resethartracker)
- [resetSession](../wiki/lib.resources.network-manager.NetworkManager#resetsession)
- [settleCCYLimiter](../wiki/lib.resources.network-manager.NetworkManager#settleccylimiter)
- [settleQueue](../wiki/lib.resources.network-manager.NetworkManager#settlequeue)
- [settleRateLimiter](../wiki/lib.resources.network-manager.NetworkManager#settleratelimiter)
- [writeHarFile](../wiki/lib.resources.network-manager.NetworkManager#writeharfile)

## Constructors

### constructor

• **new NetworkManager**(`resources`)

Creates a new network manager
Should not be called directly, but through the static setup function.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `resources` | [`iCPSAppOptions`](../wiki/app.factory#icpsappoptions) | The global configuration resources - because Resources Singleton is not yet available, but required for setup |

#### Defined in

[lib/resources/network-manager.ts:208](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L208)

## Properties

### \_axios

• **\_axios**: `AxiosInstance`

Local axios instance to handle network requests

#### Defined in

[lib/resources/network-manager.ts:175](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L175)

___

### \_harTracker

• `Optional` **\_harTracker**: `AxiosHarTracker`

Axios HAR tracker to capture network requests

#### Defined in

[lib/resources/network-manager.ts:201](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L201)

___

### \_headerJar

• **\_headerJar**: [`HeaderJar`](../wiki/lib.resources.network-manager.HeaderJar)

Collection of header values and cookies that are applied based on the request

#### Defined in

[lib/resources/network-manager.ts:196](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L196)

___

### \_rateLimiter

• **\_rateLimiter**: `default`<`default`, `QueueAddOptions`\>

Queue to enable metadata rate limiting. Applied to regular (non-streaming) requests

#### Defined in

[lib/resources/network-manager.ts:180](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L180)

___

### \_streamingAxios

• **\_streamingAxios**: `AxiosInstance`

A separate axios instance to handle stream based downloads of assets
This allows us to bypass har files for those big files - additionally HarTracker is not handling the stream correctly

#### Defined in

[lib/resources/network-manager.ts:186](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L186)

___

### \_streamingCCYLimiter

• **\_streamingCCYLimiter**: `default`<`default`, `QueueAddOptions`\>

Queue to enable CCY rate limiting. Applied to streaming requests

#### Defined in

[lib/resources/network-manager.ts:191](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L191)

## Accessors

### photosUrl

• `set` **photosUrl**(`url`): `void`

Sets the photos URL including the default path to be the default base url going forward

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `url` | `string` | The url to set, including the protocol and port. |

#### Returns

`void`

#### Defined in

[lib/resources/network-manager.ts:382](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L382)

___

### scnt

• `set` **scnt**(`scnt`): `void`

Persists the scnt header required for the MFA flow and adds the relevant header to the header jar

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `scnt` | `string` | The scnt value to use |

#### Returns

`void`

#### Defined in

[lib/resources/network-manager.ts:345](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L345)

___

### sessionId

• `set` **sessionId**(`sessionId`): `void`

Persists the X-Apple-Id-Session-Id header required for the MFA flow, stores it as sessionSecret and adds the relevant header to the header jar

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `sessionId` | `string` | The session id value to use |

#### Returns

`void`

#### Defined in

[lib/resources/network-manager.ts:354](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L354)

___

### sessionToken

• `set` **sessionToken**(`sessionToken`): `void`

Persist the session token as session secret, required for setup

#### Parameters

| Name | Type |
| :------ | :------ |
| `sessionToken` | `string` |

#### Returns

`void`

#### Defined in

[lib/resources/network-manager.ts:363](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L363)

## Methods

### applyPCSResponse

▸ **applyPCSResponse**(`pcsResponse`): `void`

Applies the acquired PCS cookies received from the PCS request to the header jar.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `pcsResponse` | [`PCSResponse`](../wiki/lib.resources.network-types#pcsresponse) | The response received from the server |

#### Returns

`void`

#### Defined in

[lib/resources/network-manager.ts:433](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L433)

___

### applyPhotosSetupResponse

▸ **applyPhotosSetupResponse**(`photosSetupResponse`): `void`

Applies configurations from the response received after the photos setup request. This includes information about the available zones.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `photosSetupResponse` | [`PhotosSetupResponse`](../wiki/lib.resources.network-types#photossetupresponse) | The response received from the server |

#### Returns

`void`

#### Defined in

[lib/resources/network-manager.ts:441](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L441)

___

### applySetupResponse

▸ **applySetupResponse**(`setupResponse`): `boolean`

Applies configurations from the response received after the setup request. This includes setting the photos URL and persisting the iCloud authentication cookies.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `setupResponse` | [`SetupResponse`](../wiki/lib.resources.network-types#setupresponse) | The response received from the server |

#### Returns

`boolean`

True if necessary PCS cookies were found, false otherwise

#### Defined in

[lib/resources/network-manager.ts:418](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L418)

___

### applySigninResponse

▸ **applySigninResponse**(`signinResponse`): `void`

Applies configurations from the response received if the MFA code is required. This includes setting the AASP cookie, the scnt header and session token.

#### Parameters

| Name | Type |
| :------ | :------ |
| `signinResponse` | [`SigninResponse`](../wiki/lib.resources.network-types#signinresponse) |

#### Returns

`void`

#### Defined in

[lib/resources/network-manager.ts:391](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L391)

___

### applyTrustResponse

▸ **applyTrustResponse**(`trustResponse`): `void`

Applies configurations from the response received after the device was trusted. This includes setting the trust and session token.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `trustResponse` | [`TrustResponse`](../wiki/lib.resources.network-types#trustresponse) | The response received from the server |

#### Returns

`void`

#### Defined in

[lib/resources/network-manager.ts:408](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L408)

___

### downloadData

▸ **downloadData**(`url`, `location`): `Promise`<`void`\>

Downloads the provided url's content and writes it to the provided location
Uses the CCY limiter to ensure that the network is not overwhelmed

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `url` | `string` | The url to download |
| `location` | `string` | The location to write the file to (existing files will be overwritten) |

#### Returns

`Promise`<`void`\>

A promise, that resolves once the download has been completed, or rejects if the download was not successful.

#### Defined in

[lib/resources/network-manager.ts:501](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L501)

___

### get

▸ **get**<`T`, `R`, `D`\>(`url`, `config?`): `Promise`<`R`\>

Perform a GET request using the local axios instance and configuration
Uses metadata rate limiting to ensure that the request is not sent too often

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `any` |
| `R` | `AxiosResponse`<`T`, `any`\> |
| `D` | `any` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `url` | `string` | The url to request |
| `config?` | `AxiosRequestConfig`<`D`\> | Additional configuration |

#### Returns

`Promise`<`R`\>

A promise, that resolves once the request has been completed, or rejects if the request was not successful.

#### Defined in

[lib/resources/network-manager.ts:478](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L478)

___

### iCloudRegionUrl

▸ **iCloudRegionUrl**(`region?`): ``"icloud.com.cn"`` \| ``"icloud.com"``

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `region` | [`Region`](../wiki/lib.resources.main.Resources.Types.Region) | The region to use, currently set region in resource manager is set as default |

#### Returns

``"icloud.com.cn"`` \| ``"icloud.com"``

'icloud.com.cn' if region is set to 'china', 'icloud.com' otherwise

#### Defined in

[lib/resources/network-manager.ts:372](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L372)

___

### post

▸ **post**<`T`, `R`, `D`\>(`url`, `data?`, `config?`): `Promise`<`R`\>

Perform a POST request using the local axios instance and configuration
Uses metadata rate limiting to ensure that the request is not sent too often

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `any` |
| `R` | `AxiosResponse`<`T`, `any`\> |
| `D` | `any` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `url` | `string` | The url to request |
| `data?` | `D` | The data to send |
| `config?` | `AxiosRequestConfig`<`D`\> | Additional configuration |

#### Returns

`Promise`<`R`\>

A promise, that resolves once the request has been completed, or rejects if the request was not successful.

#### Defined in

[lib/resources/network-manager.ts:467](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L467)

___

### put

▸ **put**<`T`, `R`, `D`\>(`url`, `data?`, `config?`): `Promise`<`R`\>

Perform a PUT request using the local axios instance and configuration
Uses metadata rate limiting to ensure that the request is not sent too often

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `any` |
| `R` | `AxiosResponse`<`T`, `any`\> |
| `D` | `any` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `url` | `string` | The url to request |
| `data?` | `D` | The data to send |
| `config?` | `AxiosRequestConfig`<`D`\> | Additional configuration |

#### Returns

`Promise`<`R`\>

A promise, that resolves once the request has been completed.

#### Defined in

[lib/resources/network-manager.ts:490](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L490)

___

### resetHarTracker

▸ **resetHarTracker**(`tracker`): `void`

Resets the generated HAR file to make sure it does not grow too much while reusing the same instance
Unfortunately the relevant members are private, so we have to cast it to any

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tracker` | `AxiosHarTracker` | The AxiosHarTracker instance to reset |

#### Returns

`void`

#### Defined in

[lib/resources/network-manager.ts:260](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L260)

___

### resetSession

▸ **resetSession**(): `Promise`<`void`\>

This closes the current session, clears resources that are not persisted and writes the HAR file to disk, in case network capture is enabled

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/resources/network-manager.ts:240](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L240)

___

### settleCCYLimiter

▸ **settleCCYLimiter**(): `Promise`<`void`\>

Settles the CCY limiter queue

#### Returns

`Promise`<`void`\>

**`See`**

[settleQueue](../wiki/lib.resources.network-manager.NetworkManager#settlequeue)

#### Defined in

[lib/resources/network-manager.ts:288](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L288)

___

### settleQueue

▸ **settleQueue**(`queue`, `clearQueuedJobs?`): `Promise`<`void`\>

Makes sure that the queue is settled before continuing (no more pending or running jobs)
Pending jobs will be cancelled and running jobs will be awaited

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `queue` | `default`<`default`, `QueueAddOptions`\> | `undefined` | The queue to settle |
| `clearQueuedJobs` | `boolean` | `true` | - |

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/resources/network-manager.ts:298](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L298)

___

### settleRateLimiter

▸ **settleRateLimiter**(): `Promise`<`void`\>

Settles the rate limiter queue

#### Returns

`Promise`<`void`\>

**`See`**

[settleQueue](../wiki/lib.resources.network-manager.NetworkManager#settlequeue)

#### Defined in

[lib/resources/network-manager.ts:279](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L279)

___

### writeHarFile

▸ **writeHarFile**(): `Promise`<`boolean`\>

Writes the HAR file to disk, if network capture was enabled

#### Returns

`Promise`<`boolean`\>

- Returns a promise that resolves to false, if network capture was disabled or no entries were captured, true if a file was written

#### Defined in

[lib/resources/network-manager.ts:316](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/network-manager.ts#L316)
