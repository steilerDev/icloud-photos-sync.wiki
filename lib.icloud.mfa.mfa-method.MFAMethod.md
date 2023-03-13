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

[src/lib/icloud/mfa/mfa-method.ts:24](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-method.ts#L24)

## Properties

### numberId

• **numberId**: `number`

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:17](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-method.ts#L17)

___

### type

• **type**: [`MFAMethodType`](../wiki/lib.icloud.mfa.mfa-method.MFAMethodType)

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:16](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-method.ts#L16)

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

[src/lib/icloud/mfa/mfa-method.ts:251](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-method.ts#L251)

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

[src/lib/icloud/mfa/mfa-method.ts:199](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-method.ts#L199)

___

### getEnterURL

▸ **getEnterURL**(): `string`

#### Returns

`string`

The appropriate URL endpoint for entering the code, given the currently selected MFA Method

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:235](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-method.ts#L235)

___

### getResendPayload

▸ **getResendPayload**(): `any`

#### Returns

`any`

The appropriate data for resending the code, given the currently selected MFA Method

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:110](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-method.ts#L110)

___

### getResendURL

▸ **getResendURL**(): `string`

#### Returns

`string`

The appropriate URL endpoint for resending the code, given the currently selected MFA Method

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:95](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-method.ts#L95)

___

### isDevice

▸ **isDevice**(): `boolean`

#### Returns

`boolean`

True, if the 'device' method is active

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:55](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-method.ts#L55)

___

### isSMS

▸ **isSMS**(): `boolean`

#### Returns

`boolean`

True, if the 'sms' method is active

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:63](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-method.ts#L63)

___

### isVoice

▸ **isVoice**(): `boolean`

#### Returns

`boolean`

True, if the 'voice' method is active

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:71](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-method.ts#L71)

___

### processResendError

▸ **processResendError**(`err`): [`iCPSError`](../wiki/app.error.error.iCPSError)

Will take the Axios Error returned from the backend, and provide a user-readable string

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `err` | `any` | The error returned |

#### Returns

[`iCPSError`](../wiki/app.error.error.iCPSError)

An iCPSError indicating the underlying issue

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:154](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-method.ts#L154)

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

[src/lib/icloud/mfa/mfa-method.ts:137](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-method.ts#L137)

___

### toString

▸ **toString**(): `string`

#### Returns

`string`

A string representation of this object

#### Defined in

[src/lib/icloud/mfa/mfa-method.ts:79](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-method.ts#L79)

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

[src/lib/icloud/mfa/mfa-method.ts:33](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/mfa/mfa-method.ts#L33)
