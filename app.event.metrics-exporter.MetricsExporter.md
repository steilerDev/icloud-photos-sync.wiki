# Class: MetricsExporter

[app/event/metrics-exporter](../wiki/app.event.metrics-exporter).MetricsExporter

This class implements exporting metrics for monitoring purposes

## Table of contents

### Constructors

- [constructor](../wiki/app.event.metrics-exporter.MetricsExporter#constructor)

### Properties

- [metricsFileDescriptor](../wiki/app.event.metrics-exporter.MetricsExporter#metricsfiledescriptor)

### Methods

- [logDataPoint](../wiki/app.event.metrics-exporter.MetricsExporter#logdatapoint)

## Constructors

### constructor

• **new MetricsExporter**()

Creates the exporter and checks for the file

#### Defined in

[app/event/metrics-exporter.ts:300](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/event/metrics-exporter.ts#L300)

## Properties

### metricsFileDescriptor

• `Private` **metricsFileDescriptor**: `number`

The opened file descriptor of the metrics file

#### Defined in

[app/event/metrics-exporter.ts:294](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/event/metrics-exporter.ts#L294)

## Methods

### logDataPoint

▸ **logDataPoint**(`dataPoint`): `void`

Appends the data point to the metrics output file

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `dataPoint` | `InfluxLineProtocolPoint` | The data point to log |

#### Returns

`void`

#### Defined in

[app/event/metrics-exporter.ts:509](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/app/event/metrics-exporter.ts#L509)
