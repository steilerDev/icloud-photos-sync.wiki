# Class: Validator

[lib/resources/validator](../wiki/lib.resources.validator).Validator

This class is responsible for validating 3rd party provided JSON based resources using previously compiled JSON schemas

## Table of contents

### Constructors

- [constructor](../wiki/lib.resources.validator.Validator#constructor)

### Properties

- [\_photosSetupResponseValidator](../wiki/lib.resources.validator.Validator#_photossetupresponsevalidator)
- [\_resendMFADeviceResponseValidator](../wiki/lib.resources.validator.Validator#_resendmfadeviceresponsevalidator)
- [\_resendMFAPhoneResponseValidator](../wiki/lib.resources.validator.Validator#_resendmfaphoneresponsevalidator)
- [\_resourceFileValidator](../wiki/lib.resources.validator.Validator#_resourcefilevalidator)
- [\_setupResponseValidator](../wiki/lib.resources.validator.Validator#_setupresponsevalidator)
- [\_signinResponseValidator](../wiki/lib.resources.validator.Validator#_signinresponsevalidator)
- [\_trustResponseValidator](../wiki/lib.resources.validator.Validator#_trustresponsevalidator)

### Methods

- [validate](../wiki/lib.resources.validator.Validator#validate)
- [validatePhotosSetupResponse](../wiki/lib.resources.validator.Validator#validatephotossetupresponse)
- [validateResendMFADeviceResponse](../wiki/lib.resources.validator.Validator#validateresendmfadeviceresponse)
- [validateResendMFAPhoneResponse](../wiki/lib.resources.validator.Validator#validateresendmfaphoneresponse)
- [validateResourceFile](../wiki/lib.resources.validator.Validator#validateresourcefile)
- [validateSetupResponse](../wiki/lib.resources.validator.Validator#validatesetupresponse)
- [validateSigninResponse](../wiki/lib.resources.validator.Validator#validatesigninresponse)
- [validateTrustResponse](../wiki/lib.resources.validator.Validator#validatetrustresponse)

## Constructors

### constructor

• **new Validator**()

## Properties

### \_photosSetupResponseValidator

• **\_photosSetupResponseValidator**: `ValidateFunction`<[`PhotosSetupResponse`](../wiki/lib.resources.network-types#photossetupresponse)\>

Validator for the iCloud photos setup response schema

#### Defined in

[lib/resources/validator.ts:60](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/validator.ts#L60)

___

### \_resendMFADeviceResponseValidator

• **\_resendMFADeviceResponseValidator**: `ValidateFunction`<[`ResendMFADeviceResponse`](../wiki/lib.resources.network-types#resendmfadeviceresponse)\>

Validator for MFA Device Response schema

#### Defined in

[lib/resources/validator.ts:40](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/validator.ts#L40)

___

### \_resendMFAPhoneResponseValidator

• **\_resendMFAPhoneResponseValidator**: `ValidateFunction`<[`ResendMFAPhoneResponse`](../wiki/lib.resources.network-types#resendmfaphoneresponse)\>

Validator for MFA Phone Response schema

#### Defined in

[lib/resources/validator.ts:45](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/validator.ts#L45)

___

### \_resourceFileValidator

• **\_resourceFileValidator**: `ValidateFunction`<[`ResourceFile`](../wiki/lib.resources.resource-types#resourcefile)\>

Validator for the resource file schema

#### Defined in

[lib/resources/validator.ts:30](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/validator.ts#L30)

___

### \_setupResponseValidator

• **\_setupResponseValidator**: `ValidateFunction`<[`SetupResponse`](../wiki/lib.resources.network-types#setupresponse)\>

Validator for the iCloud setup response schema

#### Defined in

[lib/resources/validator.ts:55](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/validator.ts#L55)

___

### \_signinResponseValidator

• **\_signinResponseValidator**: `ValidateFunction`<[`SigninResponse`](../wiki/lib.resources.network-types#signinresponse)\>

Validator for the signin response schema

#### Defined in

[lib/resources/validator.ts:35](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/validator.ts#L35)

___

### \_trustResponseValidator

• **\_trustResponseValidator**: `ValidateFunction`<[`TrustResponse`](../wiki/lib.resources.network-types#trustresponse)\>

Validator for the trust response schema

#### Defined in

[lib/resources/validator.ts:50](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/validator.ts#L50)

## Methods

### validate

▸ **validate**<`T`\>(`validator`, `errorStruct`, `data`, `...additionalValidations`): `T`

Generic validation function

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `validator` | `ValidateFunction`<`T`\> | Uses the pre-configured ajv validator to validate the data |
| `errorStruct` | [`ErrorStruct`](../wiki/app.error.error-codes#errorstruct) | The error struct to throw, in case validation fails |
| `data` | `unknown` | The data to validate |
| `...additionalValidations` | (`arg0`: `T`) => `boolean`[] | Optional additional validation functions |

#### Returns

`T`

The validated data

**`Throws`**

The error struct with context and message if validation fails

#### Defined in

[lib/resources/validator.ts:71](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/validator.ts#L71)

___

### validatePhotosSetupResponse

▸ **validatePhotosSetupResponse**(`data`): [`PhotosSetupResponse`](../wiki/lib.resources.network-types#photossetupresponse)

Validates the response from the photos setup request

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `unknown` | The data to validate |

#### Returns

[`PhotosSetupResponse`](../wiki/lib.resources.network-types#photossetupresponse)

A validated PhotosSetupResponse object

**`Throws`**

An error if the data cannot be validated

#### Defined in

[lib/resources/validator.ts:167](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/validator.ts#L167)

___

### validateResendMFADeviceResponse

▸ **validateResendMFADeviceResponse**(`data`): [`ResendMFADeviceResponse`](../wiki/lib.resources.network-types#resendmfadeviceresponse)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `unknown` |

#### Returns

[`ResendMFADeviceResponse`](../wiki/lib.resources.network-types#resendmfadeviceresponse)

#### Defined in

[lib/resources/validator.ts:116](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/validator.ts#L116)

___

### validateResendMFAPhoneResponse

▸ **validateResendMFAPhoneResponse**(`data`): [`ResendMFAPhoneResponse`](../wiki/lib.resources.network-types#resendmfaphoneresponse)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `unknown` |

#### Returns

[`ResendMFAPhoneResponse`](../wiki/lib.resources.network-types#resendmfaphoneresponse)

#### Defined in

[lib/resources/validator.ts:124](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/validator.ts#L124)

___

### validateResourceFile

▸ **validateResourceFile**(`data`): [`ResourceFile`](../wiki/lib.resources.resource-types#resourcefile)

Validates the provided data string against the resource file schema

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `unknown` | The data to validate |

#### Returns

[`ResourceFile`](../wiki/lib.resources.resource-types#resourcefile)

The parsed ResourceFile data

**`Throws`**

An error if the data cannot be parsed

#### Defined in

[lib/resources/validator.ts:93](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/validator.ts#L93)

___

### validateSetupResponse

▸ **validateSetupResponse**(`data`): [`SetupResponse`](../wiki/lib.resources.network-types#setupresponse)

Validates the response from the setup request

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `unknown` | The data to validate |

#### Returns

[`SetupResponse`](../wiki/lib.resources.network-types#setupresponse)

A validated SetupResponse object

**`Throws`**

An error if the data cannot be validated

#### Defined in

[lib/resources/validator.ts:152](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/validator.ts#L152)

___

### validateSigninResponse

▸ **validateSigninResponse**(`data`): [`SigninResponse`](../wiki/lib.resources.network-types#signinresponse)

Validates the response from the signin request

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `unknown` | The data to validate |

#### Returns

[`SigninResponse`](../wiki/lib.resources.network-types#signinresponse)

A validated SigninResponse object

**`Throws`**

An error if the data cannot be validated

#### Defined in

[lib/resources/validator.ts:107](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/validator.ts#L107)

___

### validateTrustResponse

▸ **validateTrustResponse**(`data`): [`TrustResponse`](../wiki/lib.resources.network-types#trustresponse)

Validates the response from the trust request

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `unknown` | The data to validate |

#### Returns

[`TrustResponse`](../wiki/lib.resources.network-types#trustresponse)

A validated TrustResponse object

**`Throws`**

An error if the data cannot be validated

#### Defined in

[lib/resources/validator.ts:138](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/validator.ts#L138)
