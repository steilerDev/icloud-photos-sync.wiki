# Module: lib/cli

## Table of contents

### Functions

- [setupCLI](../wiki/lib.cli#setupcli)
- [setupCLIiCloudInterface](../wiki/lib.cli#setupcliicloudinterface)

## Functions

### setupCLI

▸ **setupCLI**(): `OptionValues`

Processing CLI arguments

#### Returns

`OptionValues`

The parsed values from the commandline/environment variables

#### Defined in

[cli.ts:11](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/cli.ts#L11)

___

### setupCLIiCloudInterface

▸ **setupCLIiCloudInterface**(`iCloud`): `void`

Listen to iCloud events and provide CLI output

#### Parameters

| Name | Type |
| :------ | :------ |
| `iCloud` | [`iCloud`](../wiki/lib.icloud.icloud.iCloud) |

#### Returns

`void`

#### Defined in

[cli.ts:40](https://github.com/steilerDev/icloud-photos-sync/blob/bf495cd/rootfs/opt/icloud-photos-sync/src/lib/cli.ts#L40)
