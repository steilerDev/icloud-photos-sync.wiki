# Namespace: Resources

[lib/resources/main](../wiki/lib.resources.main).Resources

This namespace handles the static access to the singleton functions of the ResourceManager, NetworkManager, Validator and EventManager

## Table of contents

### Namespaces

- [Types](../wiki/lib.resources.main.Resources.Types)

### Variables

- [PackageInfo](../wiki/lib.resources.main.Resources#packageinfo)
- [\_instances](../wiki/lib.resources.main.Resources#_instances)

### Functions

- [emit](../wiki/lib.resources.main.Resources#emit)
- [event](../wiki/lib.resources.main.Resources#event)
- [events](../wiki/lib.resources.main.Resources#events)
- [instances](../wiki/lib.resources.main.Resources#instances)
- [logger](../wiki/lib.resources.main.Resources#logger)
- [manager](../wiki/lib.resources.main.Resources#manager)
- [network](../wiki/lib.resources.main.Resources#network)
- [setup](../wiki/lib.resources.main.Resources#setup)
- [validator](../wiki/lib.resources.main.Resources#validator)

## Variables

### PackageInfo

• `Const` **PackageInfo**: [`PackageInfo`](../wiki/lib.resources.main.Resources.Types#packageinfo)

Static package info

#### Defined in

[lib/resources/main.ts:23](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/main.ts#L23)

___

### \_instances

• **\_instances**: [`Instances`](../wiki/lib.resources.main.Resources.Types#instances)

The singleton instances of the shared resources

#### Defined in

[lib/resources/main.ts:18](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/main.ts#L18)

## Functions

### emit

▸ **emit**(`event`, `...args`): `boolean`

Emits an event on the central event bus

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `event` | [`iCPSEvent`](../wiki/lib.resources.events-types#icpsevent) | The event to emit |
| `...args` | `any`[] | Optional arguments to pass to the event |

#### Returns

`boolean`

True if the event had listeners

#### Defined in

[lib/resources/main.ts:173](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/main.ts#L173)

___

### event

▸ **event**(): [`EventManager`](../wiki/lib.resources.event-manager.EventManager)

#### Returns

[`EventManager`](../wiki/lib.resources.event-manager.EventManager)

The singleton instances of the shared event manager

**`Throws`**

If the function is called before the singleton is initiated

#### Defined in

[lib/resources/main.ts:66](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/main.ts#L66)

___

### events

▸ **events**(`listenerObject`): [`Events`](../wiki/lib.resources.main.Resources.Types#events)

Returns an event interface, that allows listening to events emitted on the event bus, while binding the listener to the registry
Used to manage listeners for the listener object

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `listenerObject` | `any` | The source of the registration request, used to track the listeners and enable cleanup |

#### Returns

[`Events`](../wiki/lib.resources.main.Resources.Types#events)

The events interface

#### Defined in

[lib/resources/main.ts:150](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/main.ts#L150)

___

### instances

▸ **instances**(): [`Instances`](../wiki/lib.resources.main.Resources.Types#instances)

#### Returns

[`Instances`](../wiki/lib.resources.main.Resources.Types#instances)

The singleton instances of the shared resources

**`Throws`**

If the function is called before the singleton is initiated

#### Defined in

[lib/resources/main.ts:54](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/main.ts#L54)

___

### logger

▸ **logger**(`source`): [`Logger`](../wiki/lib.resources.main.Resources.Types#logger)

Returns a logger interface, that allows emitting log events to the event bus by providing a source object
Used to log messages associated to the source object

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `source` | `any` | The source of the log message - either an object or a string |

#### Returns

[`Logger`](../wiki/lib.resources.main.Resources.Types#logger)

The logger interface

#### Defined in

[lib/resources/main.ts:120](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/main.ts#L120)

___

### manager

▸ **manager**(): [`ResourceManager`](../wiki/lib.resources.resource-manager.ResourceManager)

#### Returns

[`ResourceManager`](../wiki/lib.resources.resource-manager.ResourceManager)

The singleton instances of the shared resource manager

**`Throws`**

If the function is called before the singleton is initiated

#### Defined in

[lib/resources/main.ts:92](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/main.ts#L92)

___

### network

▸ **network**(): [`NetworkManager`](../wiki/lib.resources.network-manager.NetworkManager)

#### Returns

[`NetworkManager`](../wiki/lib.resources.network-manager.NetworkManager)

The singleton instances of the shared network manager

**`Throws`**

If the function is called before the singleton is initiated

#### Defined in

[lib/resources/main.ts:79](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/main.ts#L79)

___

### setup

▸ **setup**(`appOptions`): [`Instances`](../wiki/lib.resources.main.Resources.Types#instances)

Prepares the global singleton instances. This includes the ResourceManager, NetworkManager, Validator and EventManager.
This function should only be called once.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `appOptions` | [`iCPSAppOptions`](../wiki/app.factory#icpsappoptions) | The parsed app options |

#### Returns

[`Instances`](../wiki/lib.resources.main.Resources.Types#instances)

The singleton instances

**`Throws`**

If the function is called with an already initiated singleton

#### Defined in

[lib/resources/main.ts:36](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/main.ts#L36)

___

### validator

▸ **validator**(): [`Validator`](../wiki/lib.resources.validator.Validator)

#### Returns

[`Validator`](../wiki/lib.resources.validator.Validator)

The singleton instances of the shared validator

**`Throws`**

If the function is called before the singleton is initiated

#### Defined in

[lib/resources/main.ts:105](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/main.ts#L105)
