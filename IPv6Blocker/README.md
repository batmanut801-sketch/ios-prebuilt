# IPv6Blocker

Unsigned arm64 iOS dylib. It blocks IPv6 for the app it is injected into, so the app uses IPv4 only. It uses fishhook to rebind libSystem symbols in the main binary and in every loaded image (main binary, Foundation, CFNetwork and so on):

- `socket(AF_INET6, ...)` returns `-1`, errno `EAFNOSUPPORT`.
- `connect()` and `sendto()` to an `AF_INET6` address return `-1`, errno `ENETUNREACH`.
- `getaddrinfo()` drops all `AF_INET6` results. If only IPv6 addresses exist, it returns `EAI_NONAME`.

IPv4 connections are not changed. The phone's own network settings are not changed. It logs one `[IPv6Blocker]` line at load and up to 16 block lines with NSLog.

Source: https://github.com/batmanut801-sketch/ipv6blocker/blob/main/IPv6Blocker.m
Download: https://github.com/batmanut801-sketch/ipv6blocker/releases/download/dylib-2/IPv6Blocker.dylib

## How it was built

Workflow is in the ipv6blocker repo (`.github/workflows/build.yml`); a copy is in [build.yml](build.yml). Runner `macos-15-intel`. Compiler: `xcrun -sdk iphoneos clang -arch arm64 -miphoneos-version-min=13.0 -dynamiclib -fobjc-arc -framework Foundation -install_name @executable_path/IPv6Blocker.dylib IPv6Blocker.m fishhook.c`.

## How to use it

1. Get a decrypted IPA of the app.
2. Add `IPv6Blocker.dylib` to `Payload/<App>.app/`.
3. Inject it into the app binary (for example with `insert_dylib` or your signer's dylib option), load command `@executable_path/IPv6Blocker.dylib`.
4. Sign the IPA with your certificate and install it.

## Tested

The build and release workflow passed on 2026-12-30 (run 52693435069, run number 2, all steps success; dylib is Mach-O 64-bit arm64, size 67,464 bytes, install name `@executable_path/IPv6Blocker.dylib`). The dylib has not yet been tested inside a signed app on an iPhone.
