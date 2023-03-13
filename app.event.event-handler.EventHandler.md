# Interface: EventHandler

[app/event/event-handler](../wiki/app.event.event-handler).EventHandler

A generic class that can be supplied at runtime to listen for events emitted by a list of objects

## Implemented by

- [`CLIInterface`](../wiki/app.event.cli.CLIInterface)
- [`ErrorHandler`](../wiki/app.event.error-handler.ErrorHandler)
- [`MetricsExporter`](../wiki/app.event.metrics-exporter.MetricsExporter)

## Table of contents

### Methods

- [registerObjects](../wiki/app.event.event-handler.EventHandler#registerobjects)

## Methods

### registerObjects

▸ **registerObjects**(`...objects`): `void`

Registers listeners to act on the provided events

#### Parameters

| Name | Type |
| :------ | :------ |
| `...objects` | `EventEmitter`[] |

#### Returns

`void`

#### Defined in

[src/app/event/event-handler.ts:11](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/event/event-handler.ts#L11)
