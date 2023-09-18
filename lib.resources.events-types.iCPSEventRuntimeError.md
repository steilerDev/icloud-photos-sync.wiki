# Enumeration: iCPSEventRuntimeError

[lib/resources/events-types](../wiki/lib.resources.events-types).iCPSEventRuntimeError

Runtime errors

## Table of contents

### Enumeration Members

- [HANDLED\_ERROR](../wiki/lib.resources.events-types.iCPSEventRuntimeError#handled_error)
- [SCHEDULED\_ERROR](../wiki/lib.resources.events-types.iCPSEventRuntimeError#scheduled_error)

## Enumeration Members

### HANDLED\_ERROR

• **HANDLED\_ERROR** = ``"error-handled"``

Emitted upon after an unexpected error was handled by the error handler for it to get logged - provides an iCPSError as argument
Should be used to log/print fatal errors

#### Defined in

[lib/resources/events-types.ts:167](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/events-types.ts#L167)

___

### SCHEDULED\_ERROR

• **SCHEDULED\_ERROR** = ``"scheduled-error"``

Emitted upon a fatal error during the scheduled execution - provides an iCPSError as argument
Should only be handled by the error handler

#### Defined in

[lib/resources/events-types.ts:162](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/events-types.ts#L162)
