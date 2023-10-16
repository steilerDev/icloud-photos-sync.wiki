# Module: app/error/error-codes

## Table of contents

### References

- [APP\_ERR](../wiki/app.error.error-codes#app_err)
- [ARCHIVE\_ERR](../wiki/app.error.error-codes#archive_err)
- [AUTH\_ERR](../wiki/app.error.error-codes#auth_err)
- [ICLOUD\_PHOTOS\_ERR](../wiki/app.error.error-codes#icloud_photos_err)
- [LIBRARY\_ERR](../wiki/app.error.error-codes#library_err)
- [MFA\_ERR](../wiki/app.error.error-codes#mfa_err)
- [QUERY\_PARSER\_ERR](../wiki/app.error.error-codes#query_parser_err)
- [RESOURCES\_ERR](../wiki/app.error.error-codes#resources_err)
- [SYNC\_ERR](../wiki/app.error.error-codes#sync_err)
- [VALIDATOR\_ERR](../wiki/app.error.error-codes#validator_err)

### Type Aliases

- [ErrorStruct](../wiki/app.error.error-codes#errorstruct)

### Variables

- [ERR\_SIGINT](../wiki/app.error.error-codes#err_sigint)
- [ERR\_SIGTERM](../wiki/app.error.error-codes#err_sigterm)
- [ERR\_UNKNOWN](../wiki/app.error.error-codes#err_unknown)
- [FILETYPE\_REPORT](../wiki/app.error.error-codes#filetype_report)

### Functions

- [buildErrorStruct](../wiki/app.error.error-codes#builderrorstruct)

## References

### APP\_ERR

Renames and re-exports [app/error/codes/app](../wiki/app.error.codes.app)

___

### ARCHIVE\_ERR

Renames and re-exports [app/error/codes/archive](../wiki/app.error.codes.archive)

___

### AUTH\_ERR

Renames and re-exports [app/error/codes/icloud-auth](../wiki/app.error.codes.icloud-auth)

___

### ICLOUD\_PHOTOS\_ERR

Renames and re-exports [app/error/codes/icloud-photos](../wiki/app.error.codes.icloud-photos)

___

### LIBRARY\_ERR

Renames and re-exports [app/error/codes/library](../wiki/app.error.codes.library)

___

### MFA\_ERR

Renames and re-exports [app/error/codes/mfa](../wiki/app.error.codes.mfa)

___

### QUERY\_PARSER\_ERR

Renames and re-exports [app/error/codes/icloud-query-parser](../wiki/app.error.codes.icloud-query-parser)

___

### RESOURCES\_ERR

Renames and re-exports [app/error/codes/resources](../wiki/app.error.codes.resources)

___

### SYNC\_ERR

Renames and re-exports [app/error/codes/sync](../wiki/app.error.codes.sync)

___

### VALIDATOR\_ERR

Renames and re-exports [app/error/codes/validator](../wiki/app.error.codes.validator)

## Type Aliases

### ErrorStruct

Ƭ **ErrorStruct**: `Object`

Error structure for generating iCPSError objects

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `code` | `string` | The associated error code |
| `message` | `string` | A user readable message |
| `name` | `ErrorName` | The name of the error |

#### Defined in

[app/error/error-codes.ts:22](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/error/error-codes.ts#L22)

## Variables

### ERR\_SIGINT

• `Const` **ERR\_SIGINT**: [`ErrorStruct`](../wiki/app.error.error-codes#errorstruct)

#### Defined in

[app/error/error-codes.ts:71](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/error/error-codes.ts#L71)

___

### ERR\_SIGTERM

• `Const` **ERR\_SIGTERM**: [`ErrorStruct`](../wiki/app.error.error-codes#errorstruct)

#### Defined in

[app/error/error-codes.ts:77](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/error/error-codes.ts#L77)

___

### ERR\_UNKNOWN

• `Const` **ERR\_UNKNOWN**: [`ErrorStruct`](../wiki/app.error.error-codes#errorstruct)

#### Defined in

[app/error/error-codes.ts:65](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/error/error-codes.ts#L65)

___

### FILETYPE\_REPORT

• `Const` **FILETYPE\_REPORT**: [`ErrorStruct`](../wiki/app.error.error-codes#errorstruct)

#### Defined in

[app/error/error-codes.ts:83](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/error/error-codes.ts#L83)

## Functions

### buildErrorStruct

▸ **buildErrorStruct**(`name`, `errorCodePrefix`, `errorCode`, `message`): [`ErrorStruct`](../wiki/app.error.error-codes#errorstruct)

Builds an error struct using the provided parameters

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `ErrorName` | The error name |
| `errorCodePrefix` | `string` | The error code prefix |
| `errorCode` | `string` | The error code (will be combined with errorCodePrefix through '_') |
| `message` | `string` | A readable message |

#### Returns

[`ErrorStruct`](../wiki/app.error.error-codes#errorstruct)

The corresponding error construct

#### Defined in

[app/error/error-codes.ts:45](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/error/error-codes.ts#L45)
