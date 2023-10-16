# Enumeration: iCPSEventPhotos

[lib/resources/events-types](../wiki/lib.resources.events-types).iCPSEventPhotos

Possible icloud photos events

## Table of contents

### Enumeration Members

- [ERROR](../wiki/lib.resources.events-types.iCPSEventPhotos#error)
- [READY](../wiki/lib.resources.events-types.iCPSEventPhotos#ready)
- [SETUP\_COMPLETED](../wiki/lib.resources.events-types.iCPSEventPhotos#setup_completed)

## Enumeration Members

### ERROR

• **ERROR** = ``"error-photos"``

Emitted when the icloud photos library has experienced an error - provides an iCPSError as argument

#### Defined in

[lib/resources/events-types.ts:103](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L103)

___

### READY

• **READY** = ``"photos-ready"``

Emitted when the photos library is ready to use

#### Defined in

[lib/resources/events-types.ts:99](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L99)

___

### SETUP\_COMPLETED

• **SETUP\_COMPLETED** = ``"photos-setup-complete"``

Emitted when the photos library has completed it's setup

#### Defined in

[lib/resources/events-types.ts:95](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L95)
