# Module: lib/icloud/icloud-photos/constants

## Table of contents

### Enumerations

- [EVENTS](../wiki/lib.icloud.icloud-photos.constants.EVENTS)

### Variables

- [MAX\_RECORDS\_LIMIT](../wiki/lib.icloud.icloud-photos.constants#max_records_limit)
- [PATHS](../wiki/lib.icloud.icloud-photos.constants#paths)

## Variables

### MAX\_RECORDS\_LIMIT

• `Const` **MAX\_RECORDS\_LIMIT**: ``198``

The max record limit, requested & returned by iCloud.
Should be 200, but in order to divide by 3 (for albums) and 2 (for all pictures) 198 is more convenient

#### Defined in

[lib/icloud/icloud-photos/constants.ts:33](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/constants.ts#L33)

___

### PATHS

• `Const` **PATHS**: `Object`

URL paths required to perofrm queries

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `BASE_PATH` | `string` | Base Path (between Domain & EXT) |
| `EXT` | { `LIST`: `string` ; `QUERY`: `string`  } | - |
| `EXT.LIST` | `string` | - |
| `EXT.QUERY` | `string` | - |

#### Defined in

[lib/icloud/icloud-photos/constants.ts:18](https://github.com/steilerDev/icloud-photos-sync/blob/8e1c3de/rootfs/opt/icloud-photos-sync/src/lib/icloud/icloud-photos/constants.ts#L18)
