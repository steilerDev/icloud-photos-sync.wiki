# Class: Validator

[lib/resources/validator](../wiki/lib.resources.validator).Validator

This class is responsible for validating 3rd party provided JSON based resources using previously compiled JSON schemas

## Table of contents

### Constructors

- [constructor](../wiki/lib.resources.validator.Validator#constructor)

### Properties

- [\_pcsResponseValidator](../wiki/lib.resources.validator.Validator#_pcsresponsevalidator)
- [\_photosSetupResponseValidator](../wiki/lib.resources.validator.Validator#_photossetupresponsevalidator)
- [\_resendMFADeviceResponseValidator](../wiki/lib.resources.validator.Validator#_resendmfadeviceresponsevalidator)
- [\_resendMFAPhoneResponseValidator](../wiki/lib.resources.validator.Validator#_resendmfaphoneresponsevalidator)
- [\_resourceFileValidator](../wiki/lib.resources.validator.Validator#_resourcefilevalidator)
- [\_setupResponseValidator](../wiki/lib.resources.validator.Validator#_setupresponsevalidator)
- [\_signinInitResponseValidator](../wiki/lib.resources.validator.Validator#_signininitresponsevalidator)
- [\_signinResponseValidator](../wiki/lib.resources.validator.Validator#_signinresponsevalidator)
- [\_trustResponseValidator](../wiki/lib.resources.validator.Validator#_trustresponsevalidator)

### Methods

- [validate](../wiki/lib.resources.validator.Validator#validate)
- [validatePCSResponse](../wiki/lib.resources.validator.Validator#validatepcsresponse)
- [validatePhotosSetupResponse](../wiki/lib.resources.validator.Validator#validatephotossetupresponse)
- [validateResendMFADeviceResponse](../wiki/lib.resources.validator.Validator#validateresendmfadeviceresponse)
- [validateResendMFAPhoneResponse](../wiki/lib.resources.validator.Validator#validateresendmfaphoneresponse)
- [validateResourceFile](../wiki/lib.resources.validator.Validator#validateresourcefile)
- [validateSetupResponse](../wiki/lib.resources.validator.Validator#validatesetupresponse)
- [validateSigninInitResponse](../wiki/lib.resources.validator.Validator#validatesignininitresponse)
- [validateSigninResponse](../wiki/lib.resources.validator.Validator#validatesigninresponse)
- [validateTrustResponse](../wiki/lib.resources.validator.Validator#validatetrustresponse)

## Constructors

### constructor

• **new Validator**()

## Properties

### \_pcsResponseValidator

• **\_pcsResponseValidator**: `ValidateFunction`<[`PCSResponse`](../wiki/lib.resources.network-types#pcsresponse)\>

Validator for the PCS response schema

#### Defined in

[lib/resources/validator.ts:67](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/validator.ts#L67)

___

### \_photosSetupResponseValidator

• **\_photosSetupResponseValidator**: `ValidateFunction`<[`PhotosSetupResponse`](../wiki/lib.resources.network-types#photossetupresponse)\>

Validator for the iCloud photos setup response schema

#### Defined in

[lib/resources/validator.ts:72](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/validator.ts#L72)

___

### \_resendMFADeviceResponseValidator

• **\_resendMFADeviceResponseValidator**: `ValidateFunction`<[`ResendMFADeviceResponse`](../wiki/lib.resources.network-types#resendmfadeviceresponse)\>

Validator for MFA Device Response schema

#### Defined in

[lib/resources/validator.ts:47](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/validator.ts#L47)

___

### \_resendMFAPhoneResponseValidator

• **\_resendMFAPhoneResponseValidator**: `ValidateFunction`<[`ResendMFAPhoneResponse`](../wiki/lib.resources.network-types#resendmfaphoneresponse)\>

Validator for MFA Phone Response schema

#### Defined in

[lib/resources/validator.ts:52](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/validator.ts#L52)

___

### \_resourceFileValidator

• **\_resourceFileValidator**: `ValidateFunction`<[`ResourceFile`](../wiki/lib.resources.resource-types#resourcefile)\>

Validator for the resource file schema

#### Defined in

[lib/resources/validator.ts:32](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/validator.ts#L32)

___

### \_setupResponseValidator

• **\_setupResponseValidator**: `ValidateFunction`<[`SetupResponse`](../wiki/lib.resources.network-types#setupresponse)\>

Validator for the iCloud setup response schema

#### Defined in

[lib/resources/validator.ts:62](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/validator.ts#L62)

___

### \_signinInitResponseValidator

• **\_signinInitResponseValidator**: `ValidateFunction`<[`SigninInitResponse`](../wiki/lib.resources.network-types#signininitresponse)\>

Validator for the signin init response schema

#### Defined in

[lib/resources/validator.ts:37](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/validator.ts#L37)

___

### \_signinResponseValidator

• **\_signinResponseValidator**: `ValidateFunction`<[`SigninResponse`](../wiki/lib.resources.network-types#signinresponse)\>

Validator for the signin response schema

#### Defined in

[lib/resources/validator.ts:42](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/validator.ts#L42)

___

### \_trustResponseValidator

• **\_trustResponseValidator**: `ValidateFunction`<[`TrustResponse`](../wiki/lib.resources.network-types#trustresponse)\>

Validator for the trust response schema

#### Defined in

[lib/resources/validator.ts:57](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/validator.ts#L57)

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

[lib/resources/validator.ts:83](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/validator.ts#L83)

___

### validatePCSResponse

▸ **validatePCSResponse**(`data`): [`PCSResponse`](../wiki/lib.resources.network-types#pcsresponse)

Validates the response from the PCS acquisition request

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `unknown` | The data to validate |

#### Returns

[`PCSResponse`](../wiki/lib.resources.network-types#pcsresponse)

A validated PCSResponse object

**`Throws`**

An error if the data cannot be validated

#### Defined in

[lib/resources/validator.ts:205](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/validator.ts#L205)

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

[lib/resources/validator.ts:220](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/validator.ts#L220)

___

### validateResendMFADeviceResponse

▸ **validateResendMFADeviceResponse**(`data`): [`ResendMFADeviceResponse`](../wiki/lib.resources.network-types#resendmfadeviceresponse)

Validates the response from resending the MFA code via a device

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `unknown` | The data to validate |

#### Returns

[`ResendMFADeviceResponse`](../wiki/lib.resources.network-types#resendmfadeviceresponse)

A validated ResendMFADeviceResponse object

**`Throws`**

An error if the data cannot be validated

#### Defined in

[lib/resources/validator.ts:148](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/validator.ts#L148)

___

### validateResendMFAPhoneResponse

▸ **validateResendMFAPhoneResponse**(`data`): [`ResendMFAPhoneResponse`](../wiki/lib.resources.network-types#resendmfaphoneresponse)

Validates the response from resending the MFA code via a phone

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `unknown` | The data to validate |

#### Returns

[`ResendMFAPhoneResponse`](../wiki/lib.resources.network-types#resendmfaphoneresponse)

A validated ResendMFAPhoneResponse object

**`Throws`**

An error if the data cannot be validated

#### Defined in

[lib/resources/validator.ts:162](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/validator.ts#L162)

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

[lib/resources/validator.ts:105](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/validator.ts#L105)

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

[lib/resources/validator.ts:190](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/validator.ts#L190)

___

### validateSigninInitResponse

▸ **validateSigninInitResponse**(`data`): [`SigninInitResponse`](../wiki/lib.resources.network-types#signininitresponse)

Validates the response from the signin init request

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `unknown` | The data to validate |

#### Returns

[`SigninInitResponse`](../wiki/lib.resources.network-types#signininitresponse)

A validated SigninInitResponse object

**`Throws`**

An error if the data cannot be validated

#### Defined in

[lib/resources/validator.ts:119](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/validator.ts#L119)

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

[lib/resources/validator.ts:133](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/validator.ts#L133)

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

[lib/resources/validator.ts:176](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/validator.ts#L176)
