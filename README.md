# ccbot-deps

Binary dependencies of [ccbot](https://github.com/phosae/ccbot) that had to be repackaged. Files are published as release assets.

## onnxruntime-macos-static-xcframework-1.28.2-clean.xcframework.zip

A repackaged copy of the onnxruntime 1.28.2 static macOS xcframework, used by the `CCBotSpeechNative` Swift package.

- Source: <https://github.com/csukuangfj/onnxruntime-libs/releases/download/v1.28.2/onnxruntime-macos-static-xcframework-1.28.2.xcframework.zip>
- Source sha256: `cb0b0bec912c77229517c463e28a3fac9674c521f9599919efff1ef2b42f3da0`
- This file sha256: `70c243a3e0eec5a9446e0ea2c3036e0d21607e5e2173cb2968cb662babd16633`

The only change is the removal of three symbolic links that point at nothing. SwiftPM in Xcode 27.3 (Swift 6.4.4) refuses to extract an archive containing them ("symlink 'Resources' points to a nonexistent target"); Xcode 27.2 accepts it. No other entry is added, removed or modified.

Removed entries, all under `onnxruntime.xcframework/macos-arm64_x86_64/onnxruntime.framework/Versions/A/`:

- `Resources/Resources`
- `A`
- `Headers/Headers`

To reproduce:

```sh
curl -LO https://github.com/csukuangfj/onnxruntime-libs/releases/download/v1.28.2/onnxruntime-macos-static-xcframework-1.28.2.xcframework.zip
p=onnxruntime.xcframework/macos-arm64_x86_64/onnxruntime.framework/Versions/A
zip -d onnxruntime-macos-static-xcframework-1.28.2.xcframework.zip "$p/Resources/Resources" "$p/A" "$p/Headers/Headers"
```

The remaining entries are byte-identical to the source archive; the zip's own checksum can differ between `zip` versions.

## Licence

onnxruntime is © Microsoft Corporation, MIT licence; see `LICENSE-onnxruntime`. This repository adds no code of its own.
