# Module: lib/sync-engine/helpers/fetchAndLoad-helpers

## Table of contents

### Functions

- [convertCPLAlbums](../wiki/lib.sync-engine.helpers.fetchAndLoad-helpers#convertcplalbums)
- [convertCPLAssets](../wiki/lib.sync-engine.helpers.fetchAndLoad-helpers#convertcplassets)

## Functions

### convertCPLAlbums

▸ **convertCPLAlbums**(`cplAlbums`): `Promise`<[`Album`](../wiki/lib.photos-library.model.album.Album)[]\>

Transforms a CPLAlbum into an array of Albums

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cplAlbums` | [`CPLAlbum`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAlbum)[] | The given CPL Album |

#### Returns

`Promise`<[`Album`](../wiki/lib.photos-library.model.album.Album)[]\>

Once settled, a completely populated Album array

#### Defined in

[lib/sync-engine/helpers/fetchAndLoad-helpers.ts:38](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/helpers/fetchAndLoad-helpers.ts#L38)

___

### convertCPLAssets

▸ **convertCPLAssets**(`cplAssets`, `cplMasters`): [`Asset`](../wiki/lib.photos-library.model.asset.Asset)[]

Matches CPLAsset/CPLMaster pairs and parses their associated Asset(s)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cplAssets` | [`CPLAsset`](../wiki/lib.icloud.icloud-photos.query-parser.CPLAsset)[] | The given asset |
| `cplMasters` | [`CPLMaster`](../wiki/lib.icloud.icloud-photos.query-parser.CPLMaster)[] | The given master |

#### Returns

[`Asset`](../wiki/lib.photos-library.model.asset.Asset)[]

An array of all containing assets

#### Defined in

[lib/sync-engine/helpers/fetchAndLoad-helpers.ts:12](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/sync-engine/helpers/fetchAndLoad-helpers.ts#L12)
