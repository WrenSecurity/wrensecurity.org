---
title: New Release Signing Key
date: 2026-12-10
excerpt: |
  Wren Security has a new OpenPGP release signing key. All releases published from
  2027-01-01 onwards will be signed with the new key.
sidebar: false
---

<Post>

Wren Security is replacing its OpenPGP release signing key.
The previous key is an RSA 2048-bit key created in 2017.
The new key uses NIST P-384, its primary key is used only to certify subkeys, and releases are signed with dedicated subkeys held by individual release managers.

All Wren Security releases published from **2027-01-01** onwards will be signed with the new key:

```
B0DB D7CF C174 91BE 31EE  95BF 9CBA F0F7 AB41 E1E1
```

The previous key has not been compromised.
It will no longer be used to sign new releases, but it remains valid for verifying releases published before the transition:

```
55D6 ADA2 8F57 96F7 3ED4  F841 0E17 DF45 C081 F89B
```

The two keys have signed each other, and the transition is confirmed by a [statement signed by both keys](https://wrensecurity.org/key-transition.txt).


## What You Need to Do

If you verify Wren Security artifacts with Maven, Gradle or similar tools, add the new key to your list of trusted keys before upgrading to releases published in 2027.
Keep the previous key there as well, to verify older releases.

Both keys are available in the [KEYS](https://wrensecurity.org/KEYS) file.
See the [Signing Keys](/community/signing-keys) page for more details on how to verify release artifacts.

</Post>
