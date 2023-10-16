# Enumeration: iCPSEventApp

[lib/resources/events-types](../wiki/lib.resources.events-types).iCPSEventApp

Possible app events

## Table of contents

### Enumeration Members

- [SCHEDULED](../wiki/lib.resources.events-types.iCPSEventApp#scheduled)
- [SCHEDULED\_DONE](../wiki/lib.resources.events-types.iCPSEventApp#scheduled_done)
- [SCHEDULED\_RETRY](../wiki/lib.resources.events-types.iCPSEventApp#scheduled_retry)
- [SCHEDULED\_START](../wiki/lib.resources.events-types.iCPSEventApp#scheduled_start)
- [TOKEN](../wiki/lib.resources.events-types.iCPSEventApp#token)

## Enumeration Members

### SCHEDULED

• **SCHEDULED** = ``"scheduled"``

Emitted when the app has scheduled the next execution, but has not have previous executions - provides a date object for the next run as argument

#### Defined in

[lib/resources/events-types.ts:263](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L263)

___

### SCHEDULED\_DONE

• **SCHEDULED\_DONE** = ``"scheduled-done"``

Emitted when the app has successfully completed an execution - provides a date object for the next run as argument

#### Defined in

[lib/resources/events-types.ts:271](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L271)

___

### SCHEDULED\_RETRY

• **SCHEDULED\_RETRY** = ``"scheduled-retry"``

Emitted when the app has experienced an error and will retry - provides a date object for the next run as argument

#### Defined in

[lib/resources/events-types.ts:275](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L275)

___

### SCHEDULED\_START

• **SCHEDULED\_START** = ``"scheduled-start"``

Emitted when the app has started the next execution

#### Defined in

[lib/resources/events-types.ts:267](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L267)

___

### TOKEN

• **TOKEN** = ``"token"``

Emitted when the app should display the latest acquired token - provides the token as argument

#### Defined in

[lib/resources/events-types.ts:279](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L279)
