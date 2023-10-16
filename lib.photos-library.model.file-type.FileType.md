# Class: FileType

[lib/photos-library/model/file-type](../wiki/lib.photos-library.model.file-type).FileType

This class represents the type of file a given asset has

## Table of contents

### Constructors

- [constructor](../wiki/lib.photos-library.model.file-type.FileType#constructor)

### Properties

- [descriptor](../wiki/lib.photos-library.model.file-type.FileType#descriptor)

### Methods

- [equal](../wiki/lib.photos-library.model.file-type.FileType#equal)
- [getExtension](../wiki/lib.photos-library.model.file-type.FileType#getextension)
- [fromAssetType](../wiki/lib.photos-library.model.file-type.FileType#fromassettype)
- [fromExtension](../wiki/lib.photos-library.model.file-type.FileType#fromextension)

## Constructors

### constructor

• `Private` **new FileType**(`descriptor`)

Constructs a new FileType

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `descriptor` | `string` | The descriptor as provided by the backend |

#### Defined in

[lib/photos-library/model/file-type.ts:66](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/model/file-type.ts#L66)

## Properties

### descriptor

• **descriptor**: `string`

The descriptor, as provided by the backend

#### Defined in

[lib/photos-library/model/file-type.ts:60](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/model/file-type.ts#L60)

## Methods

### equal

▸ **equal**(`fileType`): `boolean`

Compares the given FileType to this instance

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `fileType` | [`FileType`](../wiki/lib.photos-library.model.file-type.FileType) | A FileType to compare this instance to |

#### Returns

`boolean`

True, if the given FileType is equal to this instance

#### Defined in

[lib/photos-library/model/file-type.ts:122](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/model/file-type.ts#L122)

___

### getExtension

▸ **getExtension**(): `string`

#### Returns

`string`

The FileType as a file extension

#### Defined in

[lib/photos-library/model/file-type.ts:113](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/model/file-type.ts#L113)

___

### fromAssetType

▸ `Static` **fromAssetType**(`descriptor`, `ext`): [`FileType`](../wiki/lib.photos-library.model.file-type.FileType)

Creates the file type from the backend

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `descriptor` | `string` | The descriptor as provided by the backend |
| `ext` | `string` | The extension as provided by the encoded filename |

#### Returns

[`FileType`](../wiki/lib.photos-library.model.file-type.FileType)

The newly created FileType

**`Throws`**

An iCPSError, if the provided descriptor is unknown to the script

#### Defined in

[lib/photos-library/model/file-type.ts:77](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/model/file-type.ts#L77)

___

### fromExtension

▸ `Static` **fromExtension**(`ext`): [`FileType`](../wiki/lib.photos-library.model.file-type.FileType)

Creates a file type from a file extension

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ext` | `string` | The file extension of the file |

#### Returns

[`FileType`](../wiki/lib.photos-library.model.file-type.FileType)

The newly created FileType

**`Throws`**

An iCPSError, if the provided extension is unknown to the script

#### Defined in

[lib/photos-library/model/file-type.ts:94](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/photos-library/model/file-type.ts#L94)
