# Interface: PEntity<T\>

[lib/photos-library/model/photos-entity](../wiki/lib.photos-library.model.photos-entity).PEntity

A common interface across Albums & Assets in order to re-use some code snippets

## Type parameters

| Name |
| :------ |
| `T` |

## Implemented by

- [`Album`](../wiki/lib.photos-library.model.album.Album)
- [`Asset`](../wiki/lib.photos-library.model.asset.Asset)

## Table of contents

### Methods

- [apply](../wiki/lib.photos-library.model.photos-entity.PEntity#apply)
- [equal](../wiki/lib.photos-library.model.photos-entity.PEntity#equal)
- [getDisplayName](../wiki/lib.photos-library.model.photos-entity.PEntity#getdisplayname)
- [getUUID](../wiki/lib.photos-library.model.photos-entity.PEntity#getuuid)

## Methods

### apply

▸ **apply**(`localEntity`): `T`

Applies properties of the local entity to this remote entity

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `localEntity` | `T` | The local entity's properties to be applied |

#### Returns

`T`

This object for convenient

#### Defined in

[src/lib/photos-library/model/photos-entity.ts:25](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/photos-entity.ts#L25)

___

### equal

▸ **equal**(`entity`): `boolean`

Compares this instance with a given entity

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `entity` | `T` | The entity to compare this instance to |

#### Returns

`boolean`

True, if both entities are equal

#### Defined in

[src/lib/photos-library/model/photos-entity.ts:18](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/photos-entity.ts#L18)

___

### getDisplayName

▸ **getDisplayName**(): `string`

Return the display name of this entity

#### Returns

`string`

#### Defined in

[src/lib/photos-library/model/photos-entity.ts:12](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/photos-entity.ts#L12)

___

### getUUID

▸ **getUUID**(): `string`

Returns the UUID of this entity

#### Returns

`string`

#### Defined in

[src/lib/photos-library/model/photos-entity.ts:8](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/photos-library/model/photos-entity.ts#L8)
