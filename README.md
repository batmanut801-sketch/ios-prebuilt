# ios-prebuilt

Prebuilt iOS pieces that are known to work, kept so they can be reused without redoing the work. Each folder has what the piece is, how it was built, and how to test it.

## Pieces

| Piece | What it is | Built for |
| --- | --- | --- |
| [AdTrackerBlocker](AdTrackerBlocker/README.md) | Unsigned arm64 iOS dylib that blocks requests to ad, analytics and tracker domains by hooking NSURLSession. | iPhone (arm64), iOS 13+ |

## Download

AdTrackerBlocker dylib (from the adblocker repo release):
https://github.com/batmanut801-sketch/adblocker/releases/download/dylib-8/AdTrackerBlocker.dylib

Size 69,624 bytes. The build workflow is in [AdTrackerBlocker/build.yml](AdTrackerBlocker/build.yml).

## License

MIT. See [LICENSE](LICENSE).
