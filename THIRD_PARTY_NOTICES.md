# 第三者ソフトウェア

XRiftApp のバイナリには、次の第三者ソフトウェアが含まれます。各リリースの `licenses/` ディレクトリに、依存クレートを含む完全な一覧とライセンス全文を同梱します。このファイルは主なものをまとめたものです。

| ソフトウェア | ライセンス | ソース |
| --- | --- | --- |
| Servo | MPL-2.0 | https://github.com/WebXR-JP/servo （`xrift` ブランチ） |
| SpiderMonkey (mozjs) | MPL-2.0 | https://spidermonkey.dev/ |
| wr_glyph_rasterizer | MPL-2.0 | crates.io の 0.70.1 に [パッチ](third-party/wr_glyph_rasterizer-0.70.1.patch) を適用 |
| GStreamer | LGPL-2.1-or-later | https://gstreamer.freedesktop.org/ |
| ANGLE | BSD-3-Clause | https://chromium.googlesource.com/angle/angle |
| wgpu / naga | MIT OR Apache-2.0 | https://github.com/gfx-rs/wgpu |

## MPL-2.0 のソースコード

Servo、SpiderMonkey、wr_glyph_rasterizer は MPL-2.0 です。

- XRiftApp が使う Servo の変更は、WebXR-JP/servo の `xrift` ブランチで公開しています。
- wr_glyph_rasterizer への変更は、このリポジトリの `third-party/wr_glyph_rasterizer-0.70.1.patch` で公開しています。crates.io の 0.70.1 にこのパッチを適用すると、バイナリに組み込まれたソースと一致します。

Servo への変更は engine 側のファイルに閉じており、アプリ固有のコード（embedder）は独立したクレートとして実装しています。

## GStreamer

GStreamer は LGPL-2.1-or-later のもとで、動的にリンクした DLL / 共有ライブラリとして同梱します。ソースコードは https://gstreamer.freedesktop.org/ から取得できます。プラグインには LGPL 以外のライセンスのものも含まれるため、完全な一覧は各リリースの `licenses/` を参照してください。

## その他

Rust クレートの多くは MIT または Apache-2.0 で提供されています。各クレートの著作権表示とライセンス全文は、リリースごとに生成する `licenses/` に含めます。
