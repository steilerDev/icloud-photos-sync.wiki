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

[lib/photos-library/model/photos-entity.ts:28](https://github.com/steilerDev/icloud-photos-sync/blob/9492d82/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/photos-entity.ts#L28)

___

### PLibraryProcessingQueues

Ƭ **PLibraryProcessingQueues**<`T`\>: [toBeDeleted: T[], toBeAdded: T[]]

A list of entities that need to be added or removed as part of the sync

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

[lib/photos-library/model/photos-entity.ts:35](https://github.com/steilerDev/icloud-photos-sync/blob/9492d82/rootfs/opt/icloud-photos-sync/src/lib/photos-library/model/photos-entity.ts#L35)
