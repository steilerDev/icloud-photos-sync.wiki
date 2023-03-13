# Class: MetricsExporter

[app/event/metrics-exporter](../wiki/app.event.metrics-exporter).MetricsExporter

This class implements exporting metrics for monitoring purposes

## Implements

- [`EventHandler`](../wiki/app.event.event-handler.EventHandler)

## Table of contents

### Constructors

- [constructor](../wiki/app.event.metrics-exporter.MetricsExporter#constructor)

### Properties

- [logger](../wiki/app.event.metrics-exporter.MetricsExporter#logger)
- [metricsFile](../wiki/app.event.metrics-exporter.MetricsExporter#metricsfile)

### Methods

- [handleArchiveEngine](../wiki/app.event.metrics-exporter.MetricsExporter#handlearchiveengine)
- [handleErrorHandler](../wiki/app.event.metrics-exporter.MetricsExporter#handleerrorhandler)
- [handleICloud](../wiki/app.event.metrics-exporter.MetricsExporter#handleicloud)
- [handleSyncEngine](../wiki/app.event.metrics-exporter.MetricsExporter#handlesyncengine)
- [logDataPoint](../wiki/app.event.metrics-exporter.MetricsExporter#logdatapoint)
- [registerObjects](../wiki/app.event.metrics-exporter.MetricsExporter#registerobjects)

## Constructors

### constructor

• **new MetricsExporter**(`options`)

Creates the exporter and checks for the file

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | [`iCPSAppOptions`](../wiki/app.factory#icpsappoptions) | The CLI options |

#### Defined in

[src/app/event/metrics-exporter.ts:256](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/event/metrics-exporter.ts#L256)

## Properties

### logger

• `Private` **logger**: `Logger`

Default logger for the class

#### Defined in

[src/app/event/metrics-exporter.ts:245](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/event/metrics-exporter.ts#L245)

___

### metricsFile

• `Optional` **metricsFile**: `string`

Path to the file, where metrics will be exported to. Undefined if exporter is not activated.

#### Defined in

[src/app/event/metrics-exporter.ts:250](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/event/metrics-exporter.ts#L250)

## Methods

### handleArchiveEngine

▸ `Private` **handleArchiveEngine**(`archiveEngine`): `void`

Listens to Archive Engine events and provides CLI output

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `archiveEngine` | [`ArchiveEngine`](../wiki/lib.archive-engine.archive-engine.ArchiveEngine) | The Archive Engine object to listen on |

#### Returns

`void`

#### Defined in

[src/app/event/metrics-exporter.ts:470](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/event/metrics-exporter.ts#L470)

___

### handleErrorHandler

▸ `Private` **handleErrorHandler**(`errorHandler`): `void`

Listens to Error Handler events and provides CLI output

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `errorHandler` | [`ErrorHandler`](../wiki/app.event.error-handler.ErrorHandler) | The Error Handler object to listen on |

#### Returns

`void`

#### Defined in

[src/app/event/metrics-exporter.ts:484](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/event/metrics-exporter.ts#L484)

___

### handleICloud

▸ `Private` **handleICloud**(`iCloud`): `void`

Listens to iCloud events and provides CLI output

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iCloud` | [`iCloud`](../wiki/lib.icloud.icloud.iCloud) | The iCloud object to listen on |

#### Returns

`void`

#### Defined in

[src/app/event/metrics-exporter.ts:318](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/event/metrics-exporter.ts#L318)

___

### handleSyncEngine

▸ `Private` **handleSyncEngine**(`syncEngine`): `void`

Listens to Sync Engine events and provides CLI output

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `syncEngine` | [`SyncEngine`](../wiki/lib.sync-engine.sync-engine.SyncEngine) | The Sync Engine object to listen on |

#### Returns

`void`

#### Defined in

[src/app/event/metrics-exporter.ts:366](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/event/metrics-exporter.ts#L366)

___

### logDataPoint

▸ **logDataPoint**(`dataPoint`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `dataPoint` | `InfluxLineProtocolPoint` |

#### Returns

`void`

#### Defined in

[src/app/event/metrics-exporter.ts:310](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/event/metrics-exporter.ts#L310)

___

### registerObjects

▸ **registerObjects**(`...objects`): `void`

Starts listening on class specific events on the provided object for status printing

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...objects` | `EventEmitter`[] | The EventEmitter |

#### Returns

`void`

#### Implementation of

[EventHandler](../wiki/app.event.event-handler.EventHandler).[registerObjects](../wiki/app.event.event-handler.EventHandler#registerobjects)

#### Defined in

[src/app/event/metrics-exporter.ts:279](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/app/event/metrics-exporter.ts#L279)
