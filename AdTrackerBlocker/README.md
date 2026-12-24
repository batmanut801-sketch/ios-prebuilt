# AdTrackerBlocker

Unsigned arm64 iOS dylib. It hooks `NSURLSession` `dataTask` and `uploadTask` methods and sends requests for blocked hosts to `http://0.0.0` instead, so ads, analytics and trackers cannot connect. It blocks by host suffix, so a subdomain matches its tracker domain.

Source: https://github.com/batmanut801-sketch/adblocker/blob/main/tweak.m
Download: https://github.com/batmanut801-sketch/adblocker/releases/download/dylib-8/AdTrackerBlocker.dylib

## How it was built

Workflow: [build.yml](build.yml). Runner `macos-15-intel` (starts fast; `macos-15` arm64 queue had no capacity). Compiler: `xcrun -sdk iphoneos clang -arch arm64 -dynamiclib -fobjc-arc -framework Foundation`.

## How to use it

1. Get a decrypted IPA of the app.
2. Add `AdTrackerBlocker.dylib` to `Payload/<App>.app/`.
3. Inject it into the app binary (for example with `insert_dylib` or your signer's dylib option), load command `@executable_path/AdTrackerBlocker.dylib`.
4. Sign the IPA with your certificate and install it.

## Tested

The build and release workflow passed on 2026-12-24 (run 51577083843, all steps success, dylib is Mach-O 64-bit arm64). The dylib has not yet been tested inside a signed app on an iPhone.

## Blocks these domains

Google Ads and Analytics: doubleclick.net, googlesyndication.com, googleadservices.com, google-analytics.com, app-measurement.com
Meta: facebook.com, connect.facebook.net
Ad networks: applovin.com, appvn.com, unity3d.com, vungle.com, ironsrc.com, inmobi.com, chartboost.com, adcolony.com, mopub.com, pangle.io, bytedance.com, fyber.com, tapjoy.com, startappservice.com, mbridge.com, smaato.net, pubmatic.com, openx.net, rubiconproject.com, criteo.com, taboola.com, outbrain.com
Attribution and analytics: appsflyer.com, adjust.com, branch.io, app.link, kochava.com, singular.net, mixpanel.com, amplitude.com, segment.io, segment.com, flurry.com, braze.com, appboy.com, onesignal.com, urbanairship.com, airship.com, sentry.io, bugsnag.com, datadoghq.com, newrelic.com
Crash: crashlytics.com, crashlytics.com

See `tweak.m` in the adblocker repo for the exact current list.
