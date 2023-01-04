# Class: MFAMethod

[lib/icloud/mfa/mfa-method](../wiki/lib.icloud.mfa.mfa-method).MFAMethod

## Table of contents

### Constructors

- [constructor](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#constructor)

### Properties

- [numberId](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#numberid)
- [type](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#type)

### Methods

- [enterSuccessful](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#entersuccessful)
- [getEnterPayload](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#getenterpayload)
- [getEnterURL](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#getenterurl)
- [getResendPayload](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#getresendpayload)
- [getResendURL](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#getresendurl)
- [isDevice](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#isdevice)
- [isSMS](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#issms)
- [isVoice](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#isvoice)
- [processResendError](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#processresenderror)
- [resendSuccessful](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#resendsuccessful)
- [toString](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#tostring)
- [update](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#update)

## Constructors

### constructor

• **new MFAMethod**(`mfaMethod?`, `numberId?`)

Creates a new MFAMethod object to hold status information

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `mfaMethod` | ``"device"`` \| ``"voice"`` \| ``"sms"`` | `undefined` | The method to be used. Defaults to `device` |
| `numberId` | `number` | `1` | The number id used for sending sms or voice codes. Defaults to 1 |

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:23](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/mfa/mfa-method.ts#L23)

## Properties

### numberId

• **numberId**: `number`

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:16](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/mfa/mfa-method.ts#L16)

___

### type

• **type**: [`MFAMethodType`](../wiki/lib.icloud.mfa.mfa-method.MFAMethodType)

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:15](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/mfa/mfa-method.ts#L15)

## Methods

### enterSuccessful

▸ **enterSuccessful**(`res`): `boolean`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `res` | `AxiosResponse`<`any`, `any`\> | The response received from the backend |

#### Returns

`boolean`

True, if the response was successful, based on the currently selected MFA Method

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:245](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/mfa/mfa-method.ts#L245)

___

### getEnterPayload

▸ **getEnterPayload**(`mfa`): `any`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `mfa` | `string` | The MFA code, that should be send for validation |

#### Returns

`any`

The appropriate payload for entering the code, given the currently selected MFA Method

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:193](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/mfa/mfa-method.ts#L193)

___

### getEnterURL

▸ **getEnterURL**(): `string`

#### Returns

`string`

The appropriate URL endpoint for entering the code, given the currently selected MFA Method

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:229](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/mfa/mfa-method.ts#L229)

___

### getResendPayload

▸ **getResendPayload**(): `any`

#### Returns

`any`

The appropriate data for resending the code, given the currently selected MFA Method

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:109](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/mfa/mfa-method.ts#L109)

___

### getResendURL

▸ **getResendURL**(): `string`

#### Returns

`string`

The appropriate URL endpoint for resending the code, given the currently selected MFA Method

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:94](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/mfa/mfa-method.ts#L94)

___

### isDevice

▸ **isDevice**(): `boolean`

#### Returns

`boolean`

True, if the 'device' method is active

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:54](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/mfa/mfa-method.ts#L54)

___

### isSMS

▸ **isSMS**(): `boolean`

#### Returns

`boolean`

True, if the 'sms' method is active

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:62](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/mfa/mfa-method.ts#L62)

___

### isVoice

▸ **isVoice**(): `boolean`

#### Returns

`boolean`

True, if the 'voice' method is active

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:70](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/mfa/mfa-method.ts#L70)

___

### processResendError

▸ **processResendError**(`err`): [`iCloudError`](../wiki/app.error-types.iCloudError)

Will take the Axios Error returned from the backend, and provide a user-readable string

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `err` | `any` | The error returned |

#### Returns

[`iCloudError`](../wiki/app.error-types.iCloudError)

A iCloudWarning indicating the underlying issue

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:153](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/mfa/mfa-method.ts#L153)

___

### resendSuccessful

▸ **resendSuccessful**(`res`): `boolean`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `res` | `AxiosResponse`<`any`, `any`\> | The response received from the backend |

#### Returns

`boolean`

True, if the response was successful, based on the currently selected MFA Method

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:136](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/mfa/mfa-method.ts#L136)

___

### toString

▸ **toString**(): `string`

#### Returns

`string`

A string representation of this object

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:78](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/mfa/mfa-method.ts#L78)

___

### update

▸ **update**(`mfaMethod?`, `numberId?`): `void`

Updates this object to the given method and number id

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `mfaMethod` | `string` | `undefined` | The method to be used. Defaults to `device` |
| `numberId` | `number` | `1` | The number id used for sending sms or voice codes. Defaults to 1 |

#### Returns

`void`

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:32](https://github.com/steilerDev/icloud-photos-sync/blob/6ad248a/app/src/lib/icloud/mfa/mfa-method.ts#L32)
