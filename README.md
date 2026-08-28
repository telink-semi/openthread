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
[3ae741f95](https://github.com/openthread/openthread/commit/3ae741f95e7dfb391dec35c48742862049eb62e8)
(*[instance] fix index computation in multi-instances context (#11099)*, 2025-01-10).
The original upstream README is preserved in
[README.upstream.md](README.upstream.md).

## Telink modifications

- **SED processing in RAM code**
  (`openthread:telink: add openthread sed code into ramcode`): marks the
  sleepy end device (SED) processing call tree - the tasklet scheduler,
  timers, MAC frame handling, data polling and mesh forwarding - with the
  `OT_SED_RAM` macro, placing these functions in the RAM code section where
  they execute faster than from flash on Telink SoCs, shortening the active
  time of battery powered sleepy end devices.

