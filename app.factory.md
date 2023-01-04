# Module: app/factory

## Table of contents

### Functions

- [appFactory](../wiki/app.factory#appfactory)

## Functions

### appFactory

▸ **appFactory**(`argv`): [`iCPSApp`](../wiki/app.icloud-app.iCPSApp)

This function will parse the provided string array and environment variables and return the correct application object.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `argv` | `string`[] | The argument vector to be parsed |

#### Returns

[`iCPSApp`](../wiki/app.icloud-app.iCPSApp)

- The appropriate iCloudApp object, ready to run

#### Defined in

[src/app/factory.ts:38](https://github.com/steilerDev/icloud-photos-sync/blob/0ca1c11/app/src/app/factory.ts#L38)
