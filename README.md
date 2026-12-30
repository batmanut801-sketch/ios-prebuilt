# ios-prebuilt

Prebuilt iOS pieces that are known to work, kept so they can be reused without redoing the work. Each folder has what the piece is, how it was built, and how to test it.

## Pieces

| Piece | What it is | Built for | Tested |
| --- | --- | --- | --- |
| [AdTrackerBlocker](AdTrackerBlocker/README.md) | Unsigned arm64 iOS dylib that blocks requests to ad, analytics and tracker domains by hooking NSURLSession. | iPhone (arm64), iOS 13+ | See its README. |
| [IPv6Blocker](IPv6Blocker/README.md) | Unsigned arm64 iOS dylib that blocks IPv6 at the socket and name-resolution level, so injected apps use IPv4 only. | iPhone (arm64), iOS 13+ | Build and behavior test passed in CI (macOS host). Not yet tested in a signed app on an iPhone. |

## Download

AdTrackerBlocker dylib (from the adblocker repo release):
https://github.com/batmanut801-sketch/adblocker/releases/download/1.0/AdTrackerBlocker.dylib

Size 69,624 bytes. The build workflow is in the adblocker repo.

IPv6Blocker dylib (from the ipv6blocker repo release dylib-4):
https://github.com/batmanut801-sketch/ipv6blocker/releases/download/dylib-4/IPv6Blocker.dylib

Size 67,464 bytes. Built from commit `d6001e6`. SHA256:
`464692c808b1dbf5b28b9fe912369fd8e8c1eb3d6f350b44e904058d469ab375`.
Check a download on a Mac with `shasum -a 256 IPv6Blocker.dylib`.
The build workflow is in the ipv6blocker repo and a copy is in [IPv6Blocker/build.yml](IPv6Blocker/build.yml).

## How to install a dylib

1. Get a decrypted IPA of the app.
2. Add the dylib file to `Payload/<App>.app/`.
3. Add the load command `@executable_path/<Dylib>.dylib` to the app binary, or add the dylib in your signer's dylib option.
4. In LCSign/FlareStore, add the dylib in the dylib field before you sign. Then sign and install the IPA.
5. The dylib is unsigned. Your signer signs it together with the app.

Each piece's README has its own load command and test steps.

## License

MIT. See [LICENSE](LICENSE).
