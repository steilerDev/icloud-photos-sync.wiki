# Module: lib/photos-library/model/photos-entity

## Table of contents

### Interfaces

- [PEntity](../wiki/lib.photos-library.model.photos-entity.PEntity)

### Type Aliases

- [PLibraryEntities](../wiki/lib.photos-library.model.photos-entity#plibraryentities)
- [PLibraryProcessingQueues](../wiki/lib.photos-library.model.photos-entity#plibraryprocessingqueues)

## Type Aliases

### PLibraryEntities

Ƭ **PLibraryEntities**<`T`\>: `Object`

A list of entities, keyed by their 'getUUID' function

#### Type parameters

| Name |
| :------ |
| `T` |

#### Index signature

▪ [key: `string`]: `T`

#### Defined in

[src/lib/photos-library/model/photos-entity.ts:31](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/photos-entity.ts#L31)

___

### PLibraryProcessingQueues

Ƭ **PLibraryProcessingQueues**<`T`\>: [toBeDeleted: T[], toBeAdded: T[], toBeKept: T[]]

A list of entities that need to be added, removed or kept as part of the sync

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

[src/lib/photos-library/model/photos-entity.ts:38](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/photos-entity.ts#L38)
