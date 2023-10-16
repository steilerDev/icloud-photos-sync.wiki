# Enumeration: iCPSEventCloud

[lib/resources/events-types](../wiki/lib.resources.events-types).iCPSEventCloud

Possible iCloud events

## Table of contents

### Enumeration Members

- [ACCOUNT\_READY](../wiki/lib.resources.events-types.iCPSEventCloud#account_ready)
- [AUTHENTICATED](../wiki/lib.resources.events-types.iCPSEventCloud#authenticated)
- [AUTHENTICATION\_STARTED](../wiki/lib.resources.events-types.iCPSEventCloud#authentication_started)
- [ERROR](../wiki/lib.resources.events-types.iCPSEventCloud#error)
- [MFA\_REQUIRED](../wiki/lib.resources.events-types.iCPSEventCloud#mfa_required)
- [PCS\_REQUIRED](../wiki/lib.resources.events-types.iCPSEventCloud#pcs_required)
- [SESSION\_EXPIRED](../wiki/lib.resources.events-types.iCPSEventCloud#session_expired)
- [TRUSTED](../wiki/lib.resources.events-types.iCPSEventCloud#trusted)

## Enumeration Members

### ACCOUNT\_READY

• **ACCOUNT\_READY** = ``"icloud-account_ready"``

Emitted when the iCloud account information have been retrieved

#### Defined in

[lib/resources/events-types.ts:51](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L51)

___

### AUTHENTICATED

• **AUTHENTICATED** = ``"icloud-auth_done"``

Emitted when the iCloud authentication process has completed after the MFA code has been submitted successfully

#### Defined in

[lib/resources/events-types.ts:39](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L39)

___

### AUTHENTICATION\_STARTED

• **AUTHENTICATION\_STARTED** = ``"icloud-auth_started"``

Emitted when the iCloud authentication process has started

#### Defined in

[lib/resources/events-types.ts:31](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L31)

___

### ERROR

• **ERROR** = ``"icloud-error"``

Emitted when the iCloud connection has experienced an error - provides an iCPSError as argument

#### Defined in

[lib/resources/events-types.ts:59](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L59)

___

### MFA\_REQUIRED

• **MFA\_REQUIRED** = ``"icloud-mfa_req"``

Emitted when the iCloud authentication process requires MFA input

#### Defined in

[lib/resources/events-types.ts:35](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L35)

___

### PCS\_REQUIRED

• **PCS\_REQUIRED** = ``"icloud-pcs_req"``

Emitted when ADP is enabled and PCS Cookies are required

#### Defined in

[lib/resources/events-types.ts:47](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L47)

___

### SESSION\_EXPIRED

• **SESSION\_EXPIRED** = ``"icloud-session_expired"``

Emitted if the session token expired

#### Defined in

[lib/resources/events-types.ts:55](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L55)

___

### TRUSTED

• **TRUSTED** = ``"icloud-trusted"``

Emitted when the iCloud authentication trusted this device and stored the trust token for future requests - provides the trust token as argument

#### Defined in

[lib/resources/events-types.ts:43](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L43)
