# Enumeration: iCPSEventArchiveEngine

[lib/resources/events-types](../wiki/lib.resources.events-types).iCPSEventArchiveEngine

Possible archive engine events

## Table of contents

### Enumeration Members

- [ARCHIVE\_DONE](../wiki/lib.resources.events-types.iCPSEventArchiveEngine#archive_done)
- [ARCHIVE\_START](../wiki/lib.resources.events-types.iCPSEventArchiveEngine#archive_start)
- [PERSISTING\_START](../wiki/lib.resources.events-types.iCPSEventArchiveEngine#persisting_start)
- [REMOTE\_DELETE](../wiki/lib.resources.events-types.iCPSEventArchiveEngine#remote_delete)

## Enumeration Members

### ARCHIVE\_DONE

• **ARCHIVE\_DONE** = ``"archive-done"``

Emitted when the archive engine is done archiving a path

#### Defined in

[lib/resources/events-types.ts:251](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/events-types.ts#L251)

___

### ARCHIVE\_START

• **ARCHIVE\_START** = ``"archive-start"``

Emitted when the archive engine starts archiving a path - provides the path as argument

#### Defined in

[lib/resources/events-types.ts:239](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/events-types.ts#L239)

___

### PERSISTING\_START

• **PERSISTING\_START** = ``"archive-persist_start"``

Emitted when the archive engine starts persisting assets - provides the number of assets as argument

#### Defined in

[lib/resources/events-types.ts:243](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/events-types.ts#L243)

___

### REMOTE\_DELETE

• **REMOTE\_DELETE** = ``"archive-remote_delete"``

Emitted when the archive engine starts deleting remote assets - provides the number of assets as argument

#### Defined in

[lib/resources/events-types.ts:247](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/events-types.ts#L247)
