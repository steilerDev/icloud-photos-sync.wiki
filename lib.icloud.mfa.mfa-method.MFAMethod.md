# Class: MFAMethod

[lib/icloud/mfa/mfa-method](../wiki/lib.icloud.mfa.mfa-method).MFAMethod

A class to hold the status of the currently executed MFA method

## Table of contents

### Constructors

- [constructor](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#constructor)

### Properties

- [numberId](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#numberid)
- [type](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#type)

### Accessors

- [isDevice](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#isdevice)
- [isSMS](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#issms)
- [isVoice](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#isvoice)

### Methods

- [enterSuccessful](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#entersuccessful)
- [getEnterPayload](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#getenterpayload)
- [getEnterURL](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#getenterurl)
- [getResendPayload](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#getresendpayload)
- [getResendURL](../wiki/lib.icloud.mfa.mfa-method.MFAMethod#getresendurl)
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

[lib/icloud/mfa/mfa-method.ts:30](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/mfa/mfa-method.ts#L30)

## Properties

### numberId

• **numberId**: `number`

The id of the device used

#### Defined in

[lib/icloud/mfa/mfa-method.ts:23](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/mfa/mfa-method.ts#L23)

___

### type

• **type**: [`MFAMethodType`](../wiki/lib.icloud.mfa.mfa-method.MFAMethodType)

The type of MFA method used

#### Defined in

[lib/icloud/mfa/mfa-method.ts:19](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/mfa/mfa-method.ts#L19)

## Accessors

### isDevice

• `get` **isDevice**(): `boolean`

#### Returns

`boolean`

True, if the 'device' method is active

#### Defined in

[lib/icloud/mfa/mfa-method.ts:61](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/mfa/mfa-method.ts#L61)

___

### isSMS

• `get` **isSMS**(): `boolean`

#### Returns

`boolean`

True, if the 'sms' method is active

#### Defined in

[lib/icloud/mfa/mfa-method.ts:69](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/mfa/mfa-method.ts#L69)

___

### isVoice

• `get` **isVoice**(): `boolean`

#### Returns

`boolean`

True, if the 'voice' method is active

#### Defined in

[lib/icloud/mfa/mfa-method.ts:77](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/mfa/mfa-method.ts#L77)

## Methods

### enterSuccessful

▸ **enterSuccessful**(`status`): `boolean`

Checks if the status code matches our expectation for a successful enter

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `status` | `number` | The status code for the response received from the backend |

#### Returns

`boolean`

True, if the response was successful, based on the currently selected MFA Method

#### Defined in

[lib/icloud/mfa/mfa-method.ts:210](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/mfa/mfa-method.ts#L210)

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

[lib/icloud/mfa/mfa-method.ts:158](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/mfa/mfa-method.ts#L158)

___

### getEnterURL

▸ **getEnterURL**(): `string`

#### Returns

`string`

The appropriate URL endpoint for entering the code, given the currently selected MFA Method

#### Defined in

[lib/icloud/mfa/mfa-method.ts:194](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/mfa/mfa-method.ts#L194)

___

### getResendPayload

▸ **getResendPayload**(): `any`

#### Returns

`any`

The appropriate payload for resending the code, given the currently selected MFA Method

#### Defined in

[lib/icloud/mfa/mfa-method.ts:116](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/mfa/mfa-method.ts#L116)

___

### getResendURL

▸ **getResendURL**(): `string`

#### Returns

`string`

The appropriate URL endpoint for resending the code, given the currently selected MFA Method

#### Defined in

[lib/icloud/mfa/mfa-method.ts:101](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/mfa/mfa-method.ts#L101)

___

### resendSuccessful

▸ **resendSuccessful**(`status`): `boolean`

Checks if the status code matches our expectation for a successful resend

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `status` | `number` | The status code for the response received from the backend |

#### Returns

`boolean`

True, if the response was successful, based on the currently selected MFA Method

#### Defined in

[lib/icloud/mfa/mfa-method.ts:143](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/mfa/mfa-method.ts#L143)

___

### toString

▸ **toString**(): `string`

#### Returns

`string`

A string representation of this object

#### Defined in

[lib/icloud/mfa/mfa-method.ts:85](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/mfa/mfa-method.ts#L85)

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

[lib/icloud/mfa/mfa-method.ts:39](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/icloud/mfa/mfa-method.ts#L39)
