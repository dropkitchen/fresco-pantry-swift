# Changelog

Every release records the facts needed to reproduce or audit it: artifact size per slice, the SHA-256
the manifest pins, the toolchain that built it, and the versions of the third-party components
compiled in. Appended automatically by `fresco-pantry-ios/scripts/publish.sh`.

<!-- releases are appended below this line -->

## v0.0.1 — SUPERSEDED, do not use

`Pantry.framework` shipped without an `Info.plist`, so an app cannot embed it:

```
error: Framework …/Pantry.framework did not contain an Info.plist
```

The framework itself built and linked cleanly, which is why it passed release verification — no gate
looked at the `Info.plist`, because Xcode normally generates one and the framework project here is
hand-written. `v0.0.2` fixes it and adds a gate (V20) that checks every slice.

Not deleted, and not re-pointed: SwiftPM caches resolved artifacts by checksum, so replacing the bytes
behind a published tag breaks every consumer already pinned to it. Superseding is the only safe repair.

## v0.0.1 — 2026-08-10

| | |
|---|---|
| Checksum | `f98afd977cee5bf2db18102871029640d3d94cbe7718f841bc47e84680cf2d3d` |
| Zipped | 9.1M |
| Device slice | 9.5M |
| Simulator slice |  18M |
| Built with | Xcode 26.5 |
| Kingfisher | 8.11.0 |

## v0.0.2 — 2026-08-10

| | |
|---|---|
| Checksum | `bf0eec791f80543fe98065e0054e5a2be6361d63d44785353295713f2c79f95b` |
| Zipped | 9.1M |
| Device slice | 9.5M |
| Simulator slice |  18M |
| Built with | Xcode 26.5 |
| Kingfisher | 8.11.0 |

## v0.1.0 — 2026-08-11

| | |
|---|---|
| Checksum | `b8923ac759049b18c3e5b38cead39da33e9a48a1fa5087826d43d5a05c667518` |
| Zipped | 9.2M |
| Device slice | 9.5M |
| Simulator slice |  18M |
| Built with | Xcode 26.5 |
| Kingfisher | 8.11.0 |

## v0.2.0 — 2026-08-13

| | |
|---|---|
| Checksum | `d2f0fcb80bbbd361bf4c9b24fe2886e3430e9314acbe5d604b1f9bbe32a24504` |
| Zipped |  39M |
| Device slice |  41M |
| Simulator slice |  77M |
| Built with | Xcode 26.5 |
| Kingfisher | 8.11.0 |

## v0.3.0 — 2026-08-14

| | |
|---|---|
| Checksum | `8c082cc79e6f21cd3c1a3967c126e8ba6d0a27d37703fbb30a7788cdc6cf3eb5` |
| Zipped |  41M |
| Device slice |  44M |
| Simulator slice |  83M |
| Built with | Xcode 26.5 |
| Kingfisher | 8.11.0 |

## v0.3.1 — 2026-09-11

| | |
|---|---|
| Checksum | `e7691ae8d4cd9d15fd8bef7a9186418a1224385a595cdb8b84e5d108ce21fb99` |
| Zipped |  41M |
| Device slice |  44M |
| Simulator slice |  83M |
| Built with | Xcode 26.5 |
| Kingfisher | 8.11.0 |

## v0.4.0 — 2026-09-16

| | |
|---|---|
| Checksum | `75ee4f2da5316b4f22621e26a41d91e81f6021eabd2b5bcd5a1b0f05a3a6eb16` |
| Zipped |  42M |
| Device slice |  45M |
| Simulator slice |  84M |
| Built with | Xcode 26.5 |
| Kingfisher | 8.11.0 |

## v0.5.0 — 2026-09-16

| | |
|---|---|
| Checksum | `711a94020f8e1c03ea84ab018e0eac47bcc9ee420cc86b9b8c23d26667b49a02` |
| Zipped |  42M |
| Device slice |  45M |
| Simulator slice |  84M |
| Built with | Xcode 26.5 |
| Kingfisher | 8.11.0 |

## v0.5.1 — 2026-09-24

| | |
|---|---|
| Checksum | `36c9fdec481c4020acb6ac4d8ea848c91943e0a1a4fe3ed3045506d56cf0f15b` |
| Zipped |  42M |
| Device slice |  45M |
| Simulator slice |  84M |
| Built with | Xcode 26.5 |
| Signed by | Apple Distribution: Adaptics Limited (RH9GNXSHK5) |
| Kingfisher | 8.11.0 |

## v0.6.0 — 2026-09-28

| | |
|---|---|
| Checksum | `adcf7b3d7441f141ca8021423e855ce7520e007e74f2176f13666ce190e0189c` |
| Zipped |  35M |
| Device slice |  39M |
| Simulator slice |  72M |
| Built with | Xcode 27.0 |
| Signed by | Apple Distribution: Adaptics Limited (RH9GNXSHK5) |
| Kingfisher | 8.11.0 |

## v0.6.1 — 2026-10-02

| | |
|---|---|
| Checksum | `93eeb600ca1c656b9d62e0aed3273e9e055bff56d994546aadbcab1b82298257` |
| Zipped |  35M |
| Device slice |  39M |
| Simulator slice |  72M |
| Built with | Xcode 27.0 |
| Signed by | Apple Distribution: Adaptics Limited (RH9GNXSHK5) |
| Kingfisher | 8.11.0 |

## v0.7.0 — 2026-10-14

| | |
|---|---|
| Checksum | `fff6ec1bfd97f45f3901765afca9c93f057c3b5b05f32c746213e0625741f5b0` |
| Zipped |  36M |
| Device slice |  40M |
| Simulator slice |  74M |
| Built with | Xcode 27.0 |
| Signed by | Apple Distribution: Adaptics Limited (RH9GNXSHK5) |
| Kingfisher | 8.11.0 |

## v0.7.1 — 2026-10-19

| | |
|---|---|
| Checksum | `19f46e8b8f2bac4ff95c99716fafd45416ed490f148a46f5e5e9bb4844b9b068` |
| Zipped |  35M |
| Device slice |  40M |
| Simulator slice |  74M |
| Built with | Xcode 27.0 |
| Signed by | Apple Distribution: Adaptics Limited (RH9GNXSHK5) |
| Kingfisher | 8.11.0 |

## v0.7.2 — 2026-10-20

| | |
|---|---|
| Checksum | `d59147526fdc39986defceab5d86369a73491bb75f28fc2b44280b53d83e8191` |
| Zipped |  35M |
| Device slice |  40M |
| Simulator slice |  74M |
| Built with | Xcode 27.1 |
| Signed by | Apple Distribution: Adaptics Limited (RH9GNXSHK5) |
| Kingfisher | 8.11.0 |

## v1.0.0 — 2026-10-22

| | |
|---|---|
| Checksum | `f4a0fa01b6e8cbf1f237ecad8b5452835d4d6d7228cb3a2f7461d515f0621826` |
| Zipped |  36M |
| Device slice |  40M |
| Simulator slice |  75M |
| Built with | Xcode 27.1 |
| Signed by | Apple Distribution: Adaptics Limited (RH9GNXSHK5) |
| Kingfisher | 8.11.0 |

## v1.0.1 — 2026-10-28

| | |
|---|---|
| Checksum | `69a422331c32866149a20d607c31e214b3aa35d1e32ef79f576ba4c4bb60710d` |
| Zipped |  35M |
| Device slice |  40M |
| Simulator slice |  75M |
| Built with | Xcode 27.1 |
| Signed by | Apple Distribution: Adaptics Limited (RH9GNXSHK5) |
| Kingfisher | 8.11.0 |

## v1.1.0 — 2026-10-29

| | |
|---|---|
| Checksum | `9793f172090fa33a724af45ac8940474bfb45aa904240dd2f803341dd5e3a90d` |
| Zipped |  36M |
| Device slice |  40M |
| Simulator slice |  75M |
| Built with | Xcode 27.1 |
| Signed by | Apple Distribution: Adaptics Limited (RH9GNXSHK5) |
| Kingfisher | 8.11.0 |

## v2.0.0 — 2026-11-05

| | |
|---|---|
| Checksum | `e2f484d6d3fecb806dcef40cda749a9877f51cd5d04c26959b936d4380ae9aba` |
| Zipped |  36M |
| Device slice |  40M |
| Simulator slice |  75M |
| Built with | Xcode 27.2 |
| Signed by | Apple Distribution: Adaptics Limited (RH9GNXSHK5) |
| Kingfisher | 8.11.0 |

## v3.0.0 — 2026-11-11

| | |
|---|---|
| Checksum | `e564e41be823d77fc562a037236a73be066b7c36453c8a898b59c2142733b957` |
| Zipped |  36M |
| Device slice |  40M |
| Simulator slice |  75M |
| Built with | Xcode 27.2 |
| Signed by | Apple Distribution: Adaptics Limited (RH9GNXSHK5) |
| Kingfisher | 8.11.0 |

## v3.0.1 — 2026-11-26

| | |
|---|---|
| Checksum | `0c76edd1243f8516c0a3c9155d79ce273d5a72ea1d5f33e0e871b86e1d5e056c` |
| Zipped |  35M |
| Device slice |  40M |
| Simulator slice |  75M |
| Built with | Xcode 27.2 |
| Signed by | Apple Distribution: Adaptics Limited (RH9GNXSHK5) |
| Kingfisher | 8.11.0 |

## v3.1.0 — 2026-11-27

| | |
|---|---|
| Checksum | `2a5da10dbd3a06fd9a626fec90f2e0cff17172dc800a90c3c73da9d0dfbcac88` |
| Zipped |  36M |
| Device slice |  40M |
| Simulator slice |  75M |
| Built with | Xcode 27.2 |
| Signed by | Apple Distribution: Adaptics Limited (RH9GNXSHK5) |
| Kingfisher | 8.11.0 |

## v3.1.1 — 2026-12-09

| | |
|---|---|
| Checksum | `699346f497d0db1451cca77435e2647006e9da09aa1525b7d5ff9fcd4077a7b5` |
| Zipped |  36M |
| Device slice |  40M |
| Simulator slice |  75M |
| Built with | Xcode 27.2 |
| Signed by | Apple Distribution: Adaptics Limited (RH9GNXSHK5) |
| Kingfisher | 8.11.0 |

## v3.2.0 — 2026-12-17

| | |
|---|---|
| Checksum | `8c28e4cdd61499fc6a45bee89e61ee26cca0866fd689812088ba5fabcf1dc7bb` |
| Zipped |  36M |
| Device slice |  41M |
| Simulator slice |  76M |
| Built with | Xcode 27.2 |
| Signed by | Apple Distribution: Adaptics Limited (RH9GNXSHK5) |
| Kingfisher | 8.11.0 |

## v3.2.1 — 2026-12-22

| | |
|---|---|
| Checksum | `1ec4e6280bc8b1e7267828fe6ec83358081c6f5b86c95f23635b3513785f508d` |
| Zipped |  36M |
| Device slice |  41M |
| Simulator slice |  76M |
| Built with | Xcode 27.2 |
| Signed by | Apple Distribution: Adaptics Limited (RH9GNXSHK5) |
| Kingfisher | 8.11.0 |

## v3.2.2 — 2026-12-22

| | |
|---|---|
| Checksum | `ca5a76ad62ae6f7640a731a5ddd6aed217341dc4186028fa821e11fabc749a83` |
| Zipped |  36M |
| Device slice |  41M |
| Simulator slice |  76M |
| Built with | Xcode 27.2 |
| Signed by | Apple Distribution: Adaptics Limited (RH9GNXSHK5) |
| Kingfisher | 8.11.0 |
