# Bikemap integration artifact

This branch includes the Rust XCFramework so a SwiftPM consumer can build
without a sibling checkout or an installed Rust toolchain.
The archive is committed directly to this integration branch.
It does not require Git LFS, a GitHub release, or a separate artifact download.

- Source revision: `c49890964ab30aca80d5d45f75ebf11ede2dd6a1`.
- Rust source tree (`git rev-parse HEAD:common`): `22996140b0929056ef5f967f58b6dc659f5fe628`.
- Rust compiler: `rustc 1.97.0 (2d8144b78 2026-07-07)`.
- Build: `cd common && ./build-ios.sh`, using that compiler's installed iOS targets.
- Platforms: arm64 iOS device; arm64 and x86_64 iOS Simulator.
- Archive SHA-256: `5a67e1bc163152f701bcb09e75802740f847d9f29e1b7bc64e9b0f6ea8d3dca6`.
- `common/Cargo.lock` SHA-256: `a301b9d73118ed07a78f946ba418019a645cdc9f90c6887a863c0b0fbef6e02d`.
- Generated Swift bindings SHA-256: `d3132184a3e43cd507d3464cdb7576b5372fc7b0e266c1045f1b5e306abc9c67`.

The 7 December 2026 refresh merges Ferrostar 0.60.0 at
`689d77d25b7266f007b367f25bc6fa1252b77ef0`.
The rebuilt core includes the integration branch's short-tail step-exit and
JSON round-trip fixes. The generated Swift bindings are byte-for-byte identical
to the previously committed bindings.

When Rust sources or bindings change, rebuild and replace the archive together.
From the repository root after the standard build:

```sh
ditto -c -k --keepParent common/target/ios/libferrostar-rs.xcframework \
  Binaries/libferrostar-rs.xcframework.zip
swift package compute-checksum Binaries/libferrostar-rs.xcframework.zip
```

Update this provenance and verify the consumer build with the replacement.
This packaging and the fork dependency belong only to the integration branch;
keep them out of the focused upstream PR branches.
