# ios-prebuilt

Prebuilt iOS pieces that are known to work, kept so they can be reused without redoing the work. Each folder has what the piece is, how it was built, and how to test it.

## Pieces

| Piece | What it is | Built for |
| --- | --- | --- |
| [AdTrackerBlocker](AdTrackerBlocker/README.md) | Unsigned arm64 iOS dylib that blocks requests to ad, analytics and tracker domains by hooking NSURLSession. | iPhone (arm64), iOS 13+ |
| [IPv6Blocker](IPv6Blocker/README.md) | Unsigned arm64 iOS dylib that blocks IPv6 at the socket and name-resolution level, so injected apps use IPv4 only. | iPhone (arm64), iOS 13+ |

## Download

AdTrackerBlocker dylib (from the adblocker repo release):
https://github.com/batmanut801-sketch/adblocker/releases/download/1.0/AdTrackerBlocker.dylib

Size 69,624 bytes. The build workflow is in the adblocker repo.

IPv6Blocker dylib (from the ipv6blocker repo release dylib-2):
https://github.com/batmanut801-sketch/ipv6blocker/releases/download/dylib-2/IPv6Blocker.dylib

Size 67,464 bytes. The build workflow is in the ipv6blocker repo and a copy is in [IPv6Blocker/build.yml](IPv6Blocker/build.yml).

## License

MIT. See [LICENSE](LICENSE).
