# Interface: AuthSecrets

[lib/icloud/auth](../wiki/lib.icloud.auth).AuthSecrets

Secrets, required to track authentication request across the MFA process

## Table of contents

### Properties

- [aasp](../wiki/lib.icloud.auth.AuthSecrets#aasp)
- [scnt](../wiki/lib.icloud.auth.AuthSecrets#scnt)
- [sessionId](../wiki/lib.icloud.auth.AuthSecrets#sessionid)

## Properties

### aasp

• `Optional` **aasp**: `string`

Apple session cookie during authentication

#### Defined in

[lib/icloud/auth.ts:25](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L25)

___

### scnt

• `Optional` **scnt**: `string`

Apple provided header to identify requests during authentication

#### Defined in

[lib/icloud/auth.ts:21](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L21)

___

### sessionId

• `Optional` **sessionId**: `string`

X-Apple-ID-Session-Id / X-Apple-Session-Token

#### Defined in

[lib/icloud/auth.ts:17](https://github.com/steilerDev/icloud-photos-sync/blob/2552339/rootfs/opt/icloud-photos-sync/src/lib/icloud/auth.ts#L17)
