# Enumeration: iCPSEventRuntimeWarning

[lib/resources/events-types](../wiki/lib.resources.events-types).iCPSEventRuntimeWarning

Runtime warnings, that are handled appropriately (e.g. by printing a summary and/or logging to the console and/or file)

## Table of contents

### Enumeration Members

- [ARCHIVE\_ASSET\_ERROR](../wiki/lib.resources.events-types.iCPSEventRuntimeWarning#archive_asset_error)
- [COUNT\_MISMATCH](../wiki/lib.resources.events-types.iCPSEventRuntimeWarning#count_mismatch)
- [EXTRANEOUS\_FILE](../wiki/lib.resources.events-types.iCPSEventRuntimeWarning#extraneous_file)
- [FILETYPE\_ERROR](../wiki/lib.resources.events-types.iCPSEventRuntimeWarning#filetype_error)
- [ICLOUD\_LOAD\_ERROR](../wiki/lib.resources.events-types.iCPSEventRuntimeWarning#icloud_load_error)
- [LIBRARY\_LOAD\_ERROR](../wiki/lib.resources.events-types.iCPSEventRuntimeWarning#library_load_error)
- [LINK\_ERROR](../wiki/lib.resources.events-types.iCPSEventRuntimeWarning#link_error)
- [MFA\_ERROR](../wiki/lib.resources.events-types.iCPSEventRuntimeWarning#mfa_error)
- [RESOURCE\_FILE\_ERROR](../wiki/lib.resources.events-types.iCPSEventRuntimeWarning#resource_file_error)
- [WRITE\_ALBUM\_ERROR](../wiki/lib.resources.events-types.iCPSEventRuntimeWarning#write_album_error)
- [WRITE\_ASSET\_ERROR](../wiki/lib.resources.events-types.iCPSEventRuntimeWarning#write_asset_error)

## Enumeration Members

### ARCHIVE\_ASSET\_ERROR

• **ARCHIVE\_ASSET\_ERROR** = ``"warn-archive_asset_error"``

Emitted when an asset could not be archived - provides the error and errored asset file path as argument

#### Defined in

[lib/resources/events-types.ts:147](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/events-types.ts#L147)

___

### COUNT\_MISMATCH

• **COUNT\_MISMATCH** = ``"warn-count_mismatch"``

Emitted, if the number of remote assets is not matching our expectation during sync - provides the album id, number of expected assets, actual CPL Assets and actual CPL Masters

#### Defined in

[lib/resources/events-types.ts:109](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/events-types.ts#L109)

___

### EXTRANEOUS\_FILE

• **EXTRANEOUS\_FILE** = ``"warn-extraneous_file"``

Emitted, if an extraneous file was found while loading the album tree - provides the parent directory as argument

#### Defined in

[lib/resources/events-types.ts:117](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/events-types.ts#L117)

___

### FILETYPE\_ERROR

• **FILETYPE\_ERROR** = ``"warn-filetype_error"``

Emitted when a filetype is unknown to the script - provides the extension and descriptor as arguments (if available)

#### Defined in

[lib/resources/events-types.ts:139](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/events-types.ts#L139)

___

### ICLOUD\_LOAD\_ERROR

• **ICLOUD\_LOAD\_ERROR** = ``"warn-icloud_load_error"``

Emitted, if an iCloud asset could not be loaded - provides the error, asset and master object as arguments

#### Defined in

[lib/resources/events-types.ts:121](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/events-types.ts#L121)

___

### LIBRARY\_LOAD\_ERROR

• **LIBRARY\_LOAD\_ERROR** = ``"warn-library_load_error"``

Emitted, if a local asset could not be loaded - provides the error and file path as arguments

#### Defined in

[lib/resources/events-types.ts:113](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/events-types.ts#L113)

___

### LINK\_ERROR

• **LINK\_ERROR** = ``"warn-link_error"``

Emitted when an asset cannot be linked to an album - provides the error, src and destination path as arguments

#### Defined in

[lib/resources/events-types.ts:134](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/events-types.ts#L134)

___

### MFA\_ERROR

• **MFA\_ERROR** = ``"warn-mfa_error"``

Emitted when there is an error related to the MFA flow - provides an iCPS error as argument

#### Defined in

[lib/resources/events-types.ts:143](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/events-types.ts#L143)

___

### RESOURCE\_FILE\_ERROR

• **RESOURCE\_FILE\_ERROR** = ``"warn-resource_file_error"``

Emitted when there is a problem reading/writing the resource file - provides the iCPSError as argument

#### Defined in

[lib/resources/events-types.ts:151](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/events-types.ts#L151)

___

### WRITE\_ALBUM\_ERROR

• **WRITE\_ALBUM\_ERROR** = ``"warn-write_album_error"``

Emitted when the write process has experienced an error while writing an album - provides the error and album as argument

#### Defined in

[lib/resources/events-types.ts:130](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/events-types.ts#L130)

___

### WRITE\_ASSET\_ERROR

• **WRITE\_ASSET\_ERROR** = ``"warn-write_asset_error"``

Emitted when the write process has experienced an error while verifying a written asset - provides the error and asset as argument

#### Defined in

[lib/resources/events-types.ts:126](https://github.com/steilerDev/icloud-photos-sync/blob/43a728c/app/src/lib/resources/events-types.ts#L126)
