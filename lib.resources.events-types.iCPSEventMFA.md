# Enumeration: iCPSEventMFA

[lib/resources/events-types](../wiki/lib.resources.events-types).iCPSEventMFA

Possible MFA server events

## Table of contents

### Enumeration Members

- [ERROR](../wiki/lib.resources.events-types.iCPSEventMFA#error)
- [MFA\_NOT\_PROVIDED](../wiki/lib.resources.events-types.iCPSEventMFA#mfa_not_provided)
- [MFA\_RECEIVED](../wiki/lib.resources.events-types.iCPSEventMFA#mfa_received)
- [MFA\_RESEND](../wiki/lib.resources.events-types.iCPSEventMFA#mfa_resend)
- [STARTED](../wiki/lib.resources.events-types.iCPSEventMFA#started)

## Enumeration Members

### ERROR

• **ERROR** = ``"mfa-error"``

Emitted when the MFA server has experienced an error - provides an iCPSError as argument

#### Defined in

[lib/resources/events-types.ts:85](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L85)

___

### MFA\_NOT\_PROVIDED

• **MFA\_NOT\_PROVIDED** = ``"mfa-not_provided"``

Emitted when the MFA server has not received a valid MFA code within the timeout period

#### Defined in

[lib/resources/events-types.ts:81](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L81)

___

### MFA\_RECEIVED

• **MFA\_RECEIVED** = ``"mfa-received"``

Emitted when the MFA server has received a valid MFA code - provides the method and code as arguments

#### Defined in

[lib/resources/events-types.ts:73](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L73)

___

### MFA\_RESEND

• **MFA\_RESEND** = ``"mfa-resend"``

Emitted when the MFA server has received a request to resend the MFA code - provides the method as argument

#### Defined in

[lib/resources/events-types.ts:77](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L77)

___

### STARTED

• **STARTED** = ``"mfa-started"``

Emitted when the MFA server has started - provides the port as argument

#### Defined in

[lib/resources/events-types.ts:69](https://github.com/steilerDev/icloud-photos-sync/blob/f26620d/app/src/lib/resources/events-types.ts#L69)
