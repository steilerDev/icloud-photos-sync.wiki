# Enumeration: iCPSEventSyncEngine

[lib/resources/events-types](../wiki/lib.resources.events-types).iCPSEventSyncEngine

Possible sync engine events

## Table of contents

### Enumeration Members

- [DIFF](../wiki/lib.resources.events-types.iCPSEventSyncEngine#diff)
- [DIFF\_COMPLETED](../wiki/lib.resources.events-types.iCPSEventSyncEngine#diff_completed)
- [DONE](../wiki/lib.resources.events-types.iCPSEventSyncEngine#done)
- [FETCH\_N\_LOAD](../wiki/lib.resources.events-types.iCPSEventSyncEngine#fetch_n_load)
- [FETCH\_N\_LOAD\_COMPLETED](../wiki/lib.resources.events-types.iCPSEventSyncEngine#fetch_n_load_completed)
- [RETRY](../wiki/lib.resources.events-types.iCPSEventSyncEngine#retry)
- [START](../wiki/lib.resources.events-types.iCPSEventSyncEngine#start)
- [WRITE](../wiki/lib.resources.events-types.iCPSEventSyncEngine#write)
- [WRITE\_ALBUMS](../wiki/lib.resources.events-types.iCPSEventSyncEngine#write_albums)
- [WRITE\_ALBUMS\_COMPLETED](../wiki/lib.resources.events-types.iCPSEventSyncEngine#write_albums_completed)
- [WRITE\_ASSETS](../wiki/lib.resources.events-types.iCPSEventSyncEngine#write_assets)
- [WRITE\_ASSETS\_COMPLETED](../wiki/lib.resources.events-types.iCPSEventSyncEngine#write_assets_completed)
- [WRITE\_ASSET\_COMPLETED](../wiki/lib.resources.events-types.iCPSEventSyncEngine#write_asset_completed)
- [WRITE\_COMPLETED](../wiki/lib.resources.events-types.iCPSEventSyncEngine#write_completed)

## Enumeration Members

### DIFF

• **DIFF** = ``"sync-diff"``

Emitted when the diff process has started

#### Defined in

[lib/resources/events-types.ts:191](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L191)

___

### DIFF\_COMPLETED

• **DIFF\_COMPLETED** = ``"sync-diff_completed"``

Emitted when the diff process has completed

#### Defined in

[lib/resources/events-types.ts:195](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L195)

___

### DONE

• **DONE** = ``"sync-done"``

Emitted when the sync process has completed

#### Defined in

[lib/resources/events-types.ts:227](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L227)

___

### FETCH\_N\_LOAD

• **FETCH\_N\_LOAD** = ``"sync-fetch_n_load"``

Emitted when the fetch and load process has started

#### Defined in

[lib/resources/events-types.ts:183](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L183)

___

### FETCH\_N\_LOAD\_COMPLETED

• **FETCH\_N\_LOAD\_COMPLETED** = ``"sync-fetch_n_load_completed"``

Emitted when the fetch and load process has completed - provides the number of remote assets and albums as well as the number of local assets and albums as arguments

#### Defined in

[lib/resources/events-types.ts:187](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L187)

___

### RETRY

• **RETRY** = ``"sync-retry"``

Emitted when the sync process has experienced an error and will retry - provides the number of retries as argument as well as the iCPSError leading to the retry

#### Defined in

[lib/resources/events-types.ts:231](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L231)

___

### START

• **START** = ``"sync-start"``

Emitted when the sync process has started

#### Defined in

[lib/resources/events-types.ts:179](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L179)

___

### WRITE

• **WRITE** = ``"sync-write"``

Emitted when the write process has started

#### Defined in

[lib/resources/events-types.ts:199](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L199)

___

### WRITE\_ALBUMS

• **WRITE\_ALBUMS** = ``"sync-write_albums"``

Emitted when the write process has started writing albums - provides the number of albums to be deleted, added and kept as arguments

#### Defined in

[lib/resources/events-types.ts:215](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L215)

___

### WRITE\_ALBUMS\_COMPLETED

• **WRITE\_ALBUMS\_COMPLETED** = ``"sync-write_albums_completed"``

Emitted when the write process has completed writing all albums

#### Defined in

[lib/resources/events-types.ts:219](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L219)

___

### WRITE\_ASSETS

• **WRITE\_ASSETS** = ``"sync-write_assets"``

Emitted when the write process has started writing assets - provides the number of assets to be deleted, added and kept as arguments

#### Defined in

[lib/resources/events-types.ts:203](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L203)

___

### WRITE\_ASSETS\_COMPLETED

• **WRITE\_ASSETS\_COMPLETED** = ``"sync-write_assets_completed"``

Emitted when the write process has completed writing all assets

#### Defined in

[lib/resources/events-types.ts:211](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L211)

___

### WRITE\_ASSET\_COMPLETED

• **WRITE\_ASSET\_COMPLETED** = ``"sync-write_asset_completed"``

Emitted when the write process has completed writing an asset - provides the asset name as argument

#### Defined in

[lib/resources/events-types.ts:207](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L207)

___

### WRITE\_COMPLETED

• **WRITE\_COMPLETED** = ``"sync-write_completed"``

Emitted when the write process has completed

#### Defined in

[lib/resources/events-types.ts:223](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L223)
