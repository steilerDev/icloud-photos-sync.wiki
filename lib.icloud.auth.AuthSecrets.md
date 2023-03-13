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

[src/lib/icloud/auth.ts:28](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/auth.ts#L28)

___

### scnt

• `Optional` **scnt**: `string`

Apple provided header to identify requests during authentication

#### Defined in

[src/lib/icloud/auth.ts:24](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/auth.ts#L24)

___

### sessionId

• `Optional` **sessionId**: `string`

X-Apple-ID-Session-Id / X-Apple-Session-Token

#### Defined in

[src/lib/icloud/auth.ts:20](https://github.com/steilerDev/icloud-photos-sync/blob/e8cf488/app/src/lib/icloud/auth.ts#L20)
