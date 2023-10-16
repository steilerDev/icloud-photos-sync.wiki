# Namespace: Types

[lib/resources/main](../wiki/lib.resources.main).[Resources](../wiki/lib.resources.main.Resources).Types

Typing namespace

## Table of contents

### Enumerations

- [Region](../wiki/lib.resources.main.Resources.Types.Region)

### Type Aliases

- [Events](../wiki/lib.resources.main.Resources.Types#events)
- [Instances](../wiki/lib.resources.main.Resources.Types#instances)
- [Logger](../wiki/lib.resources.main.Resources.Types#logger)
- [PackageInfo](../wiki/lib.resources.main.Resources.Types#packageinfo)

## Type Aliases

### Events

Ƭ **Events**: `Object`

Interface to listener functions of the event bus, with a listener bound to it

#### Type declaration

| Name | Type |
| :------ | :------ |
| `on` | (`event`: [`iCPSEvent`](../wiki/lib.resources.events-types#icpsevent), `listener`: [`ListenerFunction`](../wiki/lib.resources.event-manager#listenerfunction)) => [`Events`](../wiki/lib.resources.main.Resources.Types#events) |
| `once` | (`event`: [`iCPSEvent`](../wiki/lib.resources.events-types#icpsevent), `listener`: [`ListenerFunction`](../wiki/lib.resources.event-manager#listenerfunction)) => [`Events`](../wiki/lib.resources.main.Resources.Types#events) |
| `removeListeners` | (`event?`: [`iCPSEvent`](../wiki/lib.resources.events-types#icpsevent)) => [`Events`](../wiki/lib.resources.main.Resources.Types#events) |

#### Defined in

[lib/resources/main.ts:254](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/main.ts#L254)

___

### Instances

Ƭ **Instances**: `Object`

Type holding all the singleton instances

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `event` | [`EventManager`](../wiki/lib.resources.event-manager.EventManager) | The event manager instance |
| `manager` | [`ResourceManager`](../wiki/lib.resources.resource-manager.ResourceManager) | The resource manager instance |
| `network` | [`NetworkManager`](../wiki/lib.resources.network-manager.NetworkManager) | The network manager instance |
| `validator` | [`Validator`](../wiki/lib.resources.validator.Validator) | The validator instance |

#### Defined in

[lib/resources/main.ts:184](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/main.ts#L184)

___

### Logger

Ƭ **Logger**: `Object`

Interface to logger event bus, with a source bound to it

#### Type declaration

| Name | Type |
| :------ | :------ |
| `debug` | (...`args`: `any`[]) => `void` |
| `error` | (...`args`: `any`[]) => `void` |
| `info` | (...`args`: `any`[]) => `void` |
| `log` | (...`args`: `any`[]) => `void` |
| `warn` | (...`args`: `any`[]) => `void` |

#### Defined in

[lib/resources/main.ts:223](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/main.ts#L223)

___

### PackageInfo

Ƭ **PackageInfo**: `Object`

Package Metadata

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `description` | `string` | A short description of this package |
| `name` | `string` | The name of this package |
| `version` | `string` | The version of this package |

#### Defined in

[lib/resources/main.ts:206](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/main.ts#L206)
