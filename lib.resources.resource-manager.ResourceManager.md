# Class: ResourceManager

[lib/resources/resource-manager](../wiki/lib.resources.resource-manager).ResourceManager

This class handles access to the .icloud-photos-sync resource file and handles currently applied configurations from the CLI and environment variables

## Table of contents

### Constructors

- [constructor](../wiki/lib.resources.resource-manager.ResourceManager#constructor)

### Properties

- [\_resources](../wiki/lib.resources.resource-manager.ResourceManager#_resources)

### Accessors

- [dataDir](../wiki/lib.resources.resource-manager.ResourceManager#datadir)
- [downloadThreads](../wiki/lib.resources.resource-manager.ResourceManager#downloadthreads)
- [enableCrashReporting](../wiki/lib.resources.resource-manager.ResourceManager#enablecrashreporting)
- [enableNetworkCapture](../wiki/lib.resources.resource-manager.ResourceManager#enablenetworkcapture)
- [exportMetrics](../wiki/lib.resources.resource-manager.ResourceManager#exportmetrics)
- [failOnMfa](../wiki/lib.resources.resource-manager.ResourceManager#failonmfa)
- [force](../wiki/lib.resources.resource-manager.ResourceManager#force)
- [harFilePath](../wiki/lib.resources.resource-manager.ResourceManager#harfilepath)
- [legacyLogin](../wiki/lib.resources.resource-manager.ResourceManager#legacylogin)
- [libraryVersion](../wiki/lib.resources.resource-manager.ResourceManager#libraryversion)
- [lockFilePath](../wiki/lib.resources.resource-manager.ResourceManager#lockfilepath)
- [logFilePath](../wiki/lib.resources.resource-manager.ResourceManager#logfilepath)
- [logLevel](../wiki/lib.resources.resource-manager.ResourceManager#loglevel)
- [logToCli](../wiki/lib.resources.resource-manager.ResourceManager#logtocli)
- [maxRetries](../wiki/lib.resources.resource-manager.ResourceManager#maxretries)
- [metadataRate](../wiki/lib.resources.resource-manager.ResourceManager#metadatarate)
- [metricsFilePath](../wiki/lib.resources.resource-manager.ResourceManager#metricsfilepath)
- [mfaServerPort](../wiki/lib.resources.resource-manager.ResourceManager#mfaserverport)
- [password](../wiki/lib.resources.resource-manager.ResourceManager#password)
- [primaryZone](../wiki/lib.resources.resource-manager.ResourceManager#primaryzone)
- [region](../wiki/lib.resources.resource-manager.ResourceManager#region)
- [remoteDelete](../wiki/lib.resources.resource-manager.ResourceManager#remotedelete)
- [resourceFilePath](../wiki/lib.resources.resource-manager.ResourceManager#resourcefilepath)
- [schedule](../wiki/lib.resources.resource-manager.ResourceManager#schedule)
- [sessionSecret](../wiki/lib.resources.resource-manager.ResourceManager#sessionsecret)
- [sharedZone](../wiki/lib.resources.resource-manager.ResourceManager#sharedzone)
- [sharedZoneAvailable](../wiki/lib.resources.resource-manager.ResourceManager#sharedzoneavailable)
- [silent](../wiki/lib.resources.resource-manager.ResourceManager#silent)
- [suppressWarnings](../wiki/lib.resources.resource-manager.ResourceManager#suppresswarnings)
- [trustToken](../wiki/lib.resources.resource-manager.ResourceManager#trusttoken)
- [username](../wiki/lib.resources.resource-manager.ResourceManager#username)

### Methods

- [\_readResourceFile](../wiki/lib.resources.resource-manager.ResourceManager#_readresourcefile)
- [\_writeResourceFile](../wiki/lib.resources.resource-manager.ResourceManager#_writeresourcefile)

## Constructors

### constructor

• **new ResourceManager**(`appOptions`)

Creates the resource manager, based on the previously parsed iCPSAppOptions.
Should not be called directly, but through the static setup function.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `appOptions` | [`iCPSAppOptions`](../wiki/app.factory#icpsappoptions) | The parsed app options |

#### Defined in

[lib/resources/resource-manager.ts:27](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L27)

## Properties

### \_resources

• **\_resources**: [`iCPSResources`](../wiki/lib.resources.resource-types#icpsresources)

The shared resources held by this instances of the icps application

#### Defined in

[lib/resources/resource-manager.ts:20](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L20)

## Accessors

### dataDir

• `get` **dataDir**(): `string`

#### Returns

`string`

The data dir read from the CLI Options

#### Defined in

[lib/resources/resource-manager.ts:80](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L80)

___

### downloadThreads

• `get` **downloadThreads**(): `number`

#### Returns

`number`

The number of threads to use for downloading

#### Defined in

[lib/resources/resource-manager.ts:193](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L193)

___

### enableCrashReporting

• `get` **enableCrashReporting**(): `boolean`

#### Returns

`boolean`

If the application should enable crash reporting

#### Defined in

[lib/resources/resource-manager.ts:207](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L207)

___

### enableNetworkCapture

• `get` **enableNetworkCapture**(): `boolean`

#### Returns

`boolean`

If the application should capture network traffic

#### Defined in

[lib/resources/resource-manager.ts:277](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L277)

___

### exportMetrics

• `get` **exportMetrics**(): `boolean`

#### Returns

`boolean`

If the application should export metrics

#### Defined in

[lib/resources/resource-manager.ts:263](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L263)

___

### failOnMfa

• `get` **failOnMfa**(): `boolean`

#### Returns

`boolean`

If the application should fail on MFA requirement

#### Defined in

[lib/resources/resource-manager.ts:214](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L214)

___

### force

• `get` **force**(): `boolean`

#### Returns

`boolean`

If an existing library lock should be forcefully removed

#### Defined in

[lib/resources/resource-manager.ts:221](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L221)

___

### harFilePath

• `get` **harFilePath**(): `string`

#### Returns

`string`

The path to the har file

#### Defined in

[lib/resources/resource-manager.ts:127](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L127)

___

### legacyLogin

• `get` **legacyLogin**(): `boolean`

#### Returns

`boolean`

True if legacy login should be used, false otherwise

#### Defined in

[lib/resources/resource-manager.ts:358](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L358)

___

### libraryVersion

• `get` **libraryVersion**(): `number`

Even though present in the resource file, this will only be loaded once and not re-read

#### Returns

`number`

The currently loaded libraries version

#### Defined in

[lib/resources/resource-manager.ts:138](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L138)

___

### lockFilePath

• `get` **lockFilePath**(): `string`

#### Returns

`string`

The path to the library lock file

#### Defined in

[lib/resources/resource-manager.ts:107](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L107)

___

### logFilePath

• `get` **logFilePath**(): `string`

#### Returns

`string`

The path to the log file

#### Defined in

[lib/resources/resource-manager.ts:97](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L97)

___

### logLevel

• `get` **logLevel**(): [`LogLevel`](../wiki/app.event.log.LogLevel)

#### Returns

[`LogLevel`](../wiki/app.event.log.LogLevel)

The log level of the application

#### Defined in

[lib/resources/resource-manager.ts:235](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L235)

___

### logToCli

• `get` **logToCli**(): `boolean`

#### Returns

`boolean`

If the application should log to the CLI

#### Defined in

[lib/resources/resource-manager.ts:249](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L249)

___

### maxRetries

• `get` **maxRetries**(): `number`

#### Returns

`number`

The number of retries to use for downloading

#### Defined in

[lib/resources/resource-manager.ts:186](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L186)

___

### metadataRate

• `get` **metadataRate**(): [`number`, `number`]

#### Returns

[`number`, `number`]

The rate at which the metadata should be downloaded

#### Defined in

[lib/resources/resource-manager.ts:270](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L270)

___

### metricsFilePath

• `get` **metricsFilePath**(): `string`

#### Returns

`string`

The path to the metrics file

#### Defined in

[lib/resources/resource-manager.ts:117](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L117)

___

### mfaServerPort

• `get` **mfaServerPort**(): `number`

#### Returns

`number`

The port to use for the MFA server

#### Defined in

[lib/resources/resource-manager.ts:179](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L179)

___

### password

• `get` **password**(): `string`

#### Returns

`string`

The iCloud user password

#### Defined in

[lib/resources/resource-manager.ts:172](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L172)

___

### primaryZone

• `get` **primaryZone**(): [`PhotosAccountZone`](../wiki/lib.resources.resource-types#photosaccountzone)

#### Returns

[`PhotosAccountZone`](../wiki/lib.resources.resource-types#photosaccountzone)

The primary zone of the account

**`Throws`**

If no primary zone is set

#### Defined in

[lib/resources/resource-manager.ts:312](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L312)

• `set` **primaryZone**(`primaryZone`): `void`

Sets the primary zone of the account

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `primaryZone` | [`PhotosAccountZone`](../wiki/lib.resources.resource-types#photosaccountzone) | The primary zone to set |

#### Returns

`void`

#### Defined in

[lib/resources/resource-manager.ts:324](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L324)

___

### region

• `get` **region**(): [`Region`](../wiki/lib.resources.main.Resources.Types.Region)

#### Returns

[`Region`](../wiki/lib.resources.main.Resources.Types.Region)

The region to be used for this app

#### Defined in

[lib/resources/resource-manager.ts:284](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L284)

___

### remoteDelete

• `get` **remoteDelete**(): `boolean`

#### Returns

`boolean`

If the application should delete remote files

#### Defined in

[lib/resources/resource-manager.ts:228](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L228)

___

### resourceFilePath

• `get` **resourceFilePath**(): `string`

#### Returns

`string`

The path to the resource file

#### Defined in

[lib/resources/resource-manager.ts:87](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L87)

___

### schedule

• `get` **schedule**(): `string`

#### Returns

`string`

The schedule of the application

#### Defined in

[lib/resources/resource-manager.ts:200](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L200)

___

### sessionSecret

• `get` **sessionSecret**(): `string`

#### Returns

`string`

The session secret of the account

**`Throws`**

If no session secret is set

#### Defined in

[lib/resources/resource-manager.ts:292](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L292)

• `set` **sessionSecret**(`sessionSecret`): `void`

Sets the session secret of the account

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `sessionSecret` | `string` | The session secret to set |

#### Returns

`void`

#### Defined in

[lib/resources/resource-manager.ts:304](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L304)

___

### sharedZone

• `get` **sharedZone**(): [`PhotosAccountZone`](../wiki/lib.resources.resource-types#photosaccountzone)

#### Returns

[`PhotosAccountZone`](../wiki/lib.resources.resource-types#photosaccountzone)

The shared zone of the account

**`Throws`**

If no shared zone is set

#### Defined in

[lib/resources/resource-manager.ts:332](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L332)

• `set` **sharedZone**(`sharedZone`): `void`

Sets the shared zone of the account

#### Parameters

| Name | Type |
| :------ | :------ |
| `sharedZone` | [`PhotosAccountZone`](../wiki/lib.resources.resource-types#photosaccountzone) |

#### Returns

`void`

#### Defined in

[lib/resources/resource-manager.ts:344](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L344)

___

### sharedZoneAvailable

• `get` **sharedZoneAvailable**(): `boolean`

#### Returns

`boolean`

If the shared zone is available

#### Defined in

[lib/resources/resource-manager.ts:351](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L351)

___

### silent

• `get` **silent**(): `boolean`

#### Returns

`boolean`

If the application should run in silent mode

#### Defined in

[lib/resources/resource-manager.ts:242](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L242)

___

### suppressWarnings

• `get` **suppressWarnings**(): `boolean`

#### Returns

`boolean`

If the application should suppress warnings

#### Defined in

[lib/resources/resource-manager.ts:256](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L256)

___

### trustToken

• `get` **trustToken**(): `string`

This will always read the resource file for the most recently trust token and update the internal data structure

#### Returns

`string`

The currently used trust token, or undefined if none is set.

#### Defined in

[lib/resources/resource-manager.ts:146](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L146)

• `set` **trustToken**(`trustToken`): `void`

Sets the trust token and syncs the resource file.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `trustToken` | `string` | The trust token to use |

#### Returns

`void`

#### Defined in

[lib/resources/resource-manager.ts:157](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L157)

___

### username

• `get` **username**(): `string`

#### Returns

`string`

The iCloud username

#### Defined in

[lib/resources/resource-manager.ts:165](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L165)

## Methods

### \_readResourceFile

▸ **_readResourceFile**(): [`ResourceFile`](../wiki/lib.resources.resource-types#resourcefile)

Reads the resource file from disk and parses it

#### Returns

[`ResourceFile`](../wiki/lib.resources.resource-types#resourcefile)

#### Defined in

[lib/resources/resource-manager.ts:43](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L43)

___

### \_writeResourceFile

▸ **_writeResourceFile**(): `void`

Writes the resources to the resource file

#### Returns

`void`

#### Defined in

[lib/resources/resource-manager.ts:61](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/resource-manager.ts#L61)
