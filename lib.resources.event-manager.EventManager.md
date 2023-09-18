# Class: EventManager

[lib/resources/event-manager](../wiki/lib.resources.event-manager).EventManager

This class handles access to the central event bus, provides static helper functions and keeps track of classes listening to events

## Table of contents

### Constructors

- [constructor](../wiki/lib.resources.event-manager.EventManager#constructor)

### Properties

- [\_eventBus](../wiki/lib.resources.event-manager.EventManager#_eventbus)
- [\_eventCounter](../wiki/lib.resources.event-manager.EventManager#_eventcounter)
- [\_eventRegistry](../wiki/lib.resources.event-manager.EventManager#_eventregistry)

### Methods

- [addListenerToRegistry](../wiki/lib.resources.event-manager.EventManager#addlistenertoregistry)
- [emit](../wiki/lib.resources.event-manager.EventManager#emit)
- [getEventCount](../wiki/lib.resources.event-manager.EventManager#geteventcount)
- [increaseEventCounter](../wiki/lib.resources.event-manager.EventManager#increaseeventcounter)
- [on](../wiki/lib.resources.event-manager.EventManager#on)
- [once](../wiki/lib.resources.event-manager.EventManager#once)
- [removeListenersFromRegistry](../wiki/lib.resources.event-manager.EventManager#removelistenersfromregistry)
- [resetEventCounter](../wiki/lib.resources.event-manager.EventManager#reseteventcounter)

## Constructors

### constructor

• **new EventManager**()

## Properties

### \_eventBus

• **\_eventBus**: `EventEmitter`

The central event bus

#### Defined in

[lib/resources/event-manager.ts:25](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/event-manager.ts#L25)

___

### \_eventCounter

• **\_eventCounter**: `Map`<[`iCPSEvent`](../wiki/lib.resources.events-types#icpsevent), `number`\>

Keeps track of the number of times an event was emitted

#### Defined in

[lib/resources/event-manager.ts:36](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/event-manager.ts#L36)

___

### \_eventRegistry

• **\_eventRegistry**: `Map`<`any`, `EventRegistryObject`[]\>

Keeps track of classes listening to events
This maps object instances to an array of events they are listening to

#### Defined in

[lib/resources/event-manager.ts:31](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/event-manager.ts#L31)

## Methods

### addListenerToRegistry

▸ **addListenerToRegistry**(`source`, `event`, `listener`): `void`

This functions registers the listener with the event registry

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `source` | `any` | The source of the registration request |
| `event` | [`iCPSEvent`](../wiki/lib.resources.events-types#icpsevent) | The event to listen to |
| `listener` | [`ListenerFunction`](../wiki/lib.resources.event-manager#listenerfunction) | The registered listener function |

#### Returns

`void`

#### Defined in

[lib/resources/event-manager.ts:105](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/event-manager.ts#L105)

___

### emit

▸ **emit**(`event`, `...args`): `boolean`

Emits an event on the event bus

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `event` | [`iCPSEvent`](../wiki/lib.resources.events-types#icpsevent) | The event to emit |
| `...args` | `any`[] | The arguments to pass to the event |

#### Returns

`boolean`

True if the event had listeners

#### Defined in

[lib/resources/event-manager.ts:44](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/event-manager.ts#L44)

___

### getEventCount

▸ **getEventCount**(`event`): `number`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `event` | [`iCPSEvent`](../wiki/lib.resources.events-types#icpsevent) | The event to check |

#### Returns

`number`

The number of times an event was emitted since the last reset

#### Defined in

[lib/resources/event-manager.ts:53](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/event-manager.ts#L53)

___

### increaseEventCounter

▸ **increaseEventCounter**(`event`): `void`

Increases the event counter of the associated event by one

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `event` | [`iCPSEvent`](../wiki/lib.resources.events-types#icpsevent) | The event to increase the counter of |

#### Returns

`void`

#### Defined in

[lib/resources/event-manager.ts:61](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/event-manager.ts#L61)

___

### on

▸ **on**(`source`, `event`, `listener`): [`EventManager`](../wiki/lib.resources.event-manager.EventManager)

This function adds an event listener to the event bus and registers it in the event registry

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `source` | `any` | The source of the registration request, used to track the listeners and enable cleanup |
| `event` | [`iCPSEvent`](../wiki/lib.resources.events-types#icpsevent) | The event to listen to |
| `listener` | [`ListenerFunction`](../wiki/lib.resources.event-manager#listenerfunction) | The listener function to call upon the event |

#### Returns

[`EventManager`](../wiki/lib.resources.event-manager.EventManager)

This instance for chaining

#### Defined in

[lib/resources/event-manager.ts:80](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/event-manager.ts#L80)

___

### once

▸ **once**(`source`, `event`, `listener`): [`EventManager`](../wiki/lib.resources.event-manager.EventManager)

This function adds an one-time event listener to the event bus and registers it in the event registry

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `source` | `any` | The source of the registration request, used to track the listeners and enable cleanup |
| `event` | [`iCPSEvent`](../wiki/lib.resources.events-types#icpsevent) | The event to listen to |
| `listener` | [`ListenerFunction`](../wiki/lib.resources.event-manager#listenerfunction) | The listener function to call upon the event |

#### Returns

[`EventManager`](../wiki/lib.resources.event-manager.EventManager)

This instance for chaining

#### Defined in

[lib/resources/event-manager.ts:93](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/event-manager.ts#L93)

___

### removeListenersFromRegistry

▸ **removeListenersFromRegistry**(`source`, `event?`): [`EventManager`](../wiki/lib.resources.event-manager.EventManager)

This function removes all listeners from the event bus and the event registry for the provided source

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `source` | `any` | The source to remove listeners for |
| `event?` | [`iCPSEvent`](../wiki/lib.resources.events-types#icpsevent) | Optional event to remove listeners for - otherwise all will be removed |

#### Returns

[`EventManager`](../wiki/lib.resources.event-manager.EventManager)

This instance for chaining

#### Defined in

[lib/resources/event-manager.ts:121](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/event-manager.ts#L121)

___

### resetEventCounter

▸ **resetEventCounter**(`event`): `void`

Resets the event counter of the associated event

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `event` | [`iCPSEvent`](../wiki/lib.resources.events-types#icpsevent) | The event to reset the counter of |

#### Returns

`void`

#### Defined in

[lib/resources/event-manager.ts:69](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/event-manager.ts#L69)
