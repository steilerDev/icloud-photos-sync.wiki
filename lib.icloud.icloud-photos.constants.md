# Module: lib/icloud/icloud-photos/constants

## Table of contents

### Enumerations

- [EVENTS](../wiki/lib.icloud.icloud-photos.constants.EVENTS)

### Variables

- [MAX\_RECORDS\_LIMIT](../wiki/lib.icloud.icloud-photos.constants#max_records_limit)
- [PATHS](../wiki/lib.icloud.icloud-photos.constants#paths)
- [RECORD\_CHANGE\_TAG](../wiki/lib.icloud.icloud-photos.constants#record_change_tag)

## Variables

### MAX\_RECORDS\_LIMIT

• `Const` **MAX\_RECORDS\_LIMIT**: ``198``

The max record limit, requested & returned by iCloud.
Should be 200, but in order to divide by 3 (for albums) and 2 (for all pictures) 198 is more convenient

#### Defined in

[src/lib/icloud/icloud-photos/constants.ts:38](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/constants.ts#L38)

___

### PATHS

• `Const` **PATHS**: `Object`

URL paths required to perform queries

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `BASE_PATH` | `string` | Base Path (between Domain & EXT) |
| `EXT` | { `MODIFY`: `string` ; `QUERY`: `string` ; `ZONES`: `string`  } | - |
| `EXT.MODIFY` | `string` | - |
| `EXT.QUERY` | `string` | - |
| `EXT.ZONES` | `string` | - |

#### Defined in

[src/lib/icloud/icloud-photos/constants.ts:17](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/constants.ts#L17)

___

### RECORD\_CHANGE\_TAG

• `Const` **RECORD\_CHANGE\_TAG**: ``"21h2"``

To perform an operation, a record change tag is required. Hardcoding it for now

#### Defined in

[src/lib/icloud/icloud-photos/constants.ts:32](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/icloud-photos/constants.ts#L32)
