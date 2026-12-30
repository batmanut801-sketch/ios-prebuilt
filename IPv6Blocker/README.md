# IPv6Blocker

Unsigned arm64 iOS dylib. It blocks IPv6 for the app it is injected into, so the app uses IPv4 only. It uses fishhook to rebind libSystem symbols in the main binary, in every loaded image (main binary, Foundation, CFNetwork and so on), and in images loaded later:

- `socket(AF_INET6, ...)` returns `-1`, errno `EAFNOSUPPORT`.
- `connect()` and `sendto()` to an `AF_INET6` address return `-1`, errno `ENETUNREACH`.
- `getaddrinfo()` drops all `AF_INET6` results. If only IPv6 addresses exist, it returns `EAI_NONAME`.
- `getaddrinfo()` with `hints->ai_family == AF_INET6` returns `EAI_NONAME`.

IPv4 connections are not changed. The phone's own network settings are not changed. It logs one `[IPv6Blocker]` line at load and up to 16 block lines with NSLog.

Source: https://github.com/batmanut801-sketch/ipv6blocker/blob/main/IPv6Blocker.m
Test: https://github.com/batmanut801-sketch/ipv6blocker/blob/main/tests/block_test.c
Download: https://github.com/batmanut801-sketch/ipv6blocker/releases/download/dylib-4/IPv6Blocker.dylib

## How it was built

Workflow is in the ipv6blocker repo (`.github/workflows/build.yml`); a copy is in [build.yml](build.yml). Runner `macos-15-intel`. Compiler: `xcrun -sdk iphoneos clang -arch arm64 -miphoneos-version-min=13.0 -dynamiclib -fobjc-arc -framework Foundation -install_name @executable_path/IPv6Blocker.dylib IPv6Blocker.m fishhook.c`.

The workflow also builds the same source for the macOS runner and runs `tests/block_test.c` against it. The test loads the dylib and checks that `socket(AF_INET6)` fails with `EAFNOSUPPORT`, `connect` and `sendto` to an IPv6 address fail with `ENETUNREACH`, `getaddrinfo` drops IPv6 results, and IPv4 sockets and lookups still work. The job stops if a check fails, so no release is made.

## How to use it

1. Get a decrypted IPA of the app.
2. Add `IPv6Blocker.dylib` to `Payload/<App>.app/`.
3. Inject it into the app binary (for example with `insert_dylib` or your signer's dylib option), load command `@executable_path/IPv6Blocker.dylib`.
4. In LCSign/FlareStore, add the dylib in the dylib field before you sign. Then sign the IPA with your certificate and install it.

## Release dylib-4

- URL: https://github.com/batmanut801-sketch/ipv6blocker/releases/download/dylib-4/IPv6Blocker.dylib
- Asset: `IPv6Blocker.dylib`, size 67,464 bytes
- Release title: `IPv6Blocker dylib-4`
- Commit: `d6001e60e1193ea6e52f36f4e46d57a4dc0430c1`
- SHA256: `464692c808b1dbf5b28b9fe912369fd8e8c1eb3d6f350b44e904058d469ab375`
- Type: Mach-O 64-bit arm64 dynamically linked shared library

The SHA256 is the same as `dylib-2` and `dylib-3` because the source code did not change.

## Tested

The build, the behavior test and the release workflow passed on 2026-12-30 (run 52770784857, run number 4, all steps success). The dylib has not yet been tested inside a signed app on an iPhone.

## Limits

- The dylib has only an arm64 slice. It has not been run inside a signed app on a phone.
- Code inside libSystem itself cannot be rebound with fishhook. This dylib rebinds the app, Foundation, CFNetwork and other app-side images.
- An app that uses its own DNS (for example DNS-over-HTTPS) does not go through `getaddrinfo`. Its IPv6 socket and connect calls are still blocked, but its DNS queries are not changed.
- On an arm64e app, the dylib may not load or may not block. There is no arm64e slice.
