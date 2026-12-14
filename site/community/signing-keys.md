---
title: Signing Keys
description: OpenPGP keys used to sign Wren Security releases and how to verify release artifacts.
---


# Signing Keys

---

Wren Security release artifacts are signed with OpenPGP keys.
Verify the signatures to make sure the artifacts you use were published by Wren Security and were not modified.


## Release Signing Key

All Wren Security release artifacts published from 2027-01-01 onwards are signed with the following key:

```
pub   nistp384 2026-12-09 [C] [expires: 2031-12-08]
      B0DB D7CF C174 91BE 31EE  95BF 9CBA F0F7 AB41 E1E1
uid   Wren Security (Release Signing Key) <releases@wrensecurity.org>
```

The primary key is used only to certify signing subkeys.
Releases are signed with subkeys, each of which belongs to one release manager.
When verifying signatures, trust the primary key fingerprint above – subkeys can be added or replaced without any change on your side.

The public key is available from:

* [KEYS](https://wrensecurity.org/KEYS) file on this website
* [keys.openpgp.org](https://keys.openpgp.org/search?q=B0DBD7CFC17491BE31EE95BF9CBAF0F7AB41E1E1)
* [keyserver.ubuntu.com](https://keyserver.ubuntu.com/pks/lookup?search=0xB0DBD7CFC17491BE31EE95BF9CBAF0F7AB41E1E1&op=index)


## Previous Signing Key

Releases published before 2027-01-01 are signed with the previous key:

```
pub   rsa2048 2017-07-02 [SC]
      55D6 ADA2 8F57 96F7 3ED4  F841 0E17 DF45 C081 F89B
uid   Wren Security (Official signing key of the Wren Security project) <info@wrensecurity.org>
```

The previous key has not been compromised and remains valid for verifying releases published before the transition.
The old and the new key have signed each other, and the transition is confirmed by a [statement signed by both keys](https://wrensecurity.org/key-transition.txt).


## Verifying Artifacts

Each published artifact has a detached signature in a file with the `.asc` suffix.
Import the keys and verify the signature:

```bash
curl -s https://wrensecurity.org/KEYS | gpg --import
gpg --verify <artifact>.asc <artifact>
```

Check that the output shows the primary key fingerprint `B0DB D7CF C174 91BE 31EE  95BF 9CBA F0F7 AB41 E1E1`.

When verifying dependencies with Maven, Gradle or similar tools, add the new key to your list of trusted keys.
Keep the previous key there as well, to verify older releases.


## Reporting a Compromised Key

If you suspect that a Wren Security signing key has been compromised, please follow the [disclosure policy](disclosure).
