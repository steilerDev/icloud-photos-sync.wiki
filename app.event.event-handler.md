# Module: app/event/event-handler

## Table of contents

### Interfaces

- [EventHandler](../wiki/app.event.event-handler.EventHandler)

### Functions

- [registerObjectsToEventHandlers](../wiki/app.event.event-handler#registerobjectstoeventhandlers)
- [removeObjectsFromEventHandlers](../wiki/app.event.event-handler#removeobjectsfromeventhandlers)

## Functions

### registerObjectsToEventHandlers

▸ **registerObjectsToEventHandlers**(`eventHandlers`, `...objects`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventHandlers` | [`EventHandler`](../wiki/app.event.event-handler.EventHandler)[] |
| `...objects` | `EventEmitter`[] |

#### Returns

`void`

#### Defined in

[src/app/event/event-handler.ts:14](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/app/event/event-handler.ts#L14)

___

### removeObjectsFromEventHandlers

▸ **removeObjectsFromEventHandlers**(`...objects`): `void`

This function will remove all event listeners from all provided objects

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...objects` | `EventEmitter`[] | The objects whose listeners will be removed |

#### Returns

`void`

#### Defined in

[src/app/event/event-handler.ts:24](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/app/event/event-handler.ts#L24)
