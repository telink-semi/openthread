# tl_openthread

Telink maintained fork of [OpenThread](https://github.com/openthread/openthread),
the open source Thread stack released by Google. It is the OpenThread
implementation of the Telink Zephyr SDK
([tl_zephyr](https://github.com/telink-semi/tl_zephyr)) and is pulled in
through the SDK west manifests.

This repository was previously published as `telink-semi/openthread` and has
been renamed to `tl_openthread`, so that the Telink maintained components of
the SDK are easy to identify.

## Upstream base

This branch is based on upstream OpenThread `main` at commit
[25942910a](https://github.com/openthread/openthread/commit/25942910ab57b32f73d9c56d8c6cf07c7cf98c49)
(*[crypto] allow key reference usage for ECDSA (#8961)*, 2023-04-26).
The original upstream README is preserved in
[README.upstream.md](README.upstream.md).

## Telink modifications

- **Security fix for MAC Key ID Mode 2 frame injection**
  (`[security vulnerability] fix vulnerability`, from a patch authored by
  Jonathan Hui): Thread devices use the openly specified, pre-defined MAC key
  of Key ID Mode 2 for some messages, which the Thread Specification requires
  to be processed as if they were unsecured at the MAC layer. OpenThread did
  not enforce this properly, allowing an attacker in radio proximity to inject
  arbitrary IPv6 packets into the Thread network through IEEE 802.15.4 frame
  transmissions. The fix enforces the required processing in the mesh
  forwarder.

