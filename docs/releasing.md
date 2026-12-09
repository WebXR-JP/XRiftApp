# リリース手順

このリポジトリはビルド済みアプリの配布専用です。ソースコードと詳細なビルド手順は非公開の `xrift-native` にあり、ここには置きません。

## バージョン

- タグは `vMAJOR.MINOR.PATCH`（例: `v0.1.0`）。プレリリースは `v0.1.0-beta.1` のようにする。
- `xrift-native` の `crates/xrift-client/Cargo.toml` の `version` とタグを一致させる。
- 最初のリリースは `v0.1.0` を予定している。

## 成果物

| OS | ファイル名 | 中身 |
| --- | --- | --- |
| Windows x64 | `XRiftApp-<version>-windows-x64.zip` | `XRiftApp.exe`、ANGLE（`libEGL.dll` / `libGLESv2.dll`）、GStreamer の DLL とプラグイン、`openxr_loader.dll`、必要なら VC++ ランタイム、`licenses/`、`README.txt` |
| macOS arm64 | `XRiftApp-<version>-macos-arm64.dmg` | `XRiftApp.app`（GStreamer のプラグインと dylib を同梱）、`licenses/`、`README.txt`、Applications へのリンク |
| Linux x64 | `XRiftApp-<version>-linux-x64.tar.gz` | `XRiftApp`、`licenses/`、`README.txt`（GStreamer などは同梱しない） |

`<version>` はタグから `v` を除いたもの（例: `0.1.0`）。

## 配布ビルドの前提

初回リリースまでに、次の状態にしておく。

- 起動したときに `https://app.xrift.net/` を開く（`xrift-native` の既定値で対応済み）。
- 実行ファイル名と表示名を `XRiftApp` にする。macOS は `CFBundleExecutable` / `CFBundleName` / `CFBundleDisplayName` も合わせる。
- 各アーカイブに `licenses/`（依存クレートを含む第三者ライセンスの一覧と全文）を入れる。
- MPL-2.0 の変更ソースを取得できる状態にする。Servo は `WebXR-JP/servo` の `xrift` ブランチ、`wr_glyph_rasterizer` はこのリポジトリの `third-party/wr_glyph_rasterizer-0.70.1.patch`。

## ビルドとパッケージング

`xrift-native` でビルドする。リポジトリの `docs/build.md` と `docs/status.md` を正とする。

### Windows

Windows 機で実行する（デュアルブートのため CI からは使えない）。

```powershell
pwsh -File tools/package-windows.ps1 0.1.0
```

- `build-windows.ps1` でビルドし、`XRiftApp.exe` へのリネーム、ANGLE / GStreamer の DLL、`openxr_loader.dll`、VC++ ランタイムの必要分、`licenses/`、`README.txt` をそろえて zip と SHA256 を作る。
- OpenXR ローダーは Khronos OpenXR-SDK `release-1.1.65` を CMake でビルドして同梱する（`tools/build-openxr-loader.ps1`）。
- 前提: Visual Studio Build Tools（MSVC・CMake・dumpbin）、git、GStreamer の開発用一式、`cargo-about`。
- 実機での起動確認は、この後に別途行う。

### macOS

macOS 機で、Servo が前提にしている公式 GStreamer 1.22.3 フレームワーク（`/Library/Frameworks/GStreamer.framework`）を入れてビルドする。Homebrew の GStreamer はビルド元 OS の minos を持ち、macOS 13 向けには配れない。

```sh
export PKG_CONFIG_PATH=/Library/Frameworks/GStreamer.framework/Versions/1.0/lib/pkgconfig
export PATH=/Library/Frameworks/GStreamer.framework/Versions/1.0/bin:$PATH
rustup run 1.99.1 cargo build --release -p xrift-client

cargo about generate --locked --target aarch64-apple-darwin about.hbs -o ~/licenses-macos/THIRD-PARTY-RUST.html
tools/package-macos.sh 0.1.0 ~/licenses-macos
```

- フレームワークの初回導入（`sudo installer`）は、非公開リポジトリの `docs/build.md` に手順がある。
- `tools/package-macos.sh` が `.app` を作り、40 個の GStreamer プラグインと依存 dylib を `Contents/MacOS/lib` へ集め、`@executable_path` / `@loader_path` に書き換えて ad-hoc 署名し、dmg と SHA256 を出す。
- 公証は未対応。Apple Silicon / macOS 13 以降が対象。
- 確認: 同梱バイナリの `otool -L` に外部の GStreamer / Homebrew パスが無いこと、`DYLD_PRINT_LIBRARIES=1` で `.app` 内の dylib だけが読まれること、`tests/spike.html` が `spike ok ... webgl2=ok` になること、`tests/audio.html` の WebAudio と `<audio>` が動くこと。

### Linux

Ubuntu 24.04 のコンテナでビルドする。NixOS で作ったバイナリは `/nix/store` に依存し、他のディストロで動かない。

```sh
tools/build-linux-container.sh
tools/package-linux.sh 0.1.0
```

- 同梱するのは `XRiftApp`、`licenses/`、`README.txt` だけ。GStreamer・OpenXR ローダー・glibc は利用者側のものを使う（Servo の Linux 実装はシステムの GStreamer レジストリを読み、OpenXR ローダーは実行時に読み込む）。
- 実行時依存は tar.gz 内の `README.txt` に書く（Ubuntu の `libopenxr-loader1`、`gstreamer1.0-plugins-*`、`gstreamer1.0-nice`、`gstreamer1.0-pipewire`、`ca-certificates`。Fedora は README を参照）。
- クリーンな `ubuntu:24.04` で `ldd` に `not found` が無いことと、Xvfb + llvmpipe で `tests/spike.html` が `spike ok ... webgl2=ok` になることを確認する。

## リリースチェックリスト

OS ごとに個別に判定する。揃っていない OS があっても、その OS を除いて公開してよい。

- [ ] 対象 OS で起動し、XRift のログインとワールド入室を確認した（VR は可能な範囲で）
- [ ] Linux はクリーンな `ubuntu:24.04` で `ldd` と `spike ok` を確認した
- [ ] 起動時に `https://app.xrift.net/` が開く
- [ ] 実行ファイル名・アプリ名が `XRiftApp`
- [ ] `licenses/` を同梱した
- [ ] MPL-2.0 の変更ソースの公開先が有効
- [ ] `SHA256SUMS.txt` を作った
- [ ] リリースノートに既知の制限の差分を書いた

## 公開

そろっている OS だけで公開してよい。残りの OS は、ビルドできたときに同じリリースへ追加する。

```sh
# 用意できた OS だけで公開する（例: Linux のみ）
sha256sum dist/XRiftApp-0.1.0-linux-x64.tar.gz > dist/SHA256SUMS.txt

gh release create v0.1.0 \
  dist/XRiftApp-0.1.0-linux-x64.tar.gz \
  dist/SHA256SUMS.txt \
  --title "XRiftApp v0.1.0" \
  --notes-file notes/v0.1.0.md
```

Windows 機は desktop-nix とデュアルブートで同時に使えないため、Windows 版は後から追加する。

```sh
# Windows 機でビルドしたあと、同じタグへ追加する
sha256sum dist/XRiftApp-0.1.0-* > dist/SHA256SUMS.txt
gh release upload v0.1.0 dist/XRiftApp-0.1.0-windows-x64.zip
gh release upload v0.1.0 dist/SHA256SUMS.txt --clobber
```

- アセットは公開後に追加できる。`SHA256SUMS.txt` は追加のたびに作り直し、`--clobber` で差し替える。
- まだ無い OS は、リリースノートに「Windows 版は後日追加」のように書く。
- プレリリースは `--prerelease` を付ける。

## リリースノートの雛形

```markdown
## 主な変更

-

## 既知の制限

https://github.com/WebXR-JP/XRiftApp/blob/main/docs/known-limitations.md を参照。
今回追加された制限:

-

## 動作環境

- Windows 10/11 x64（OpenXR ランタイムが必要）
- macOS 13 以降 (Apple Silicon)（窓のみ）
- Linux x64 (Wayland)（OpenXR ランタイムが必要）
```

## 未整備

- CI は未整備。現状は手動でビルドしてアップロードする。将来は `xrift-native` の Actions からこのリポジトリの Release へ成果物を送る。
- macOS の公証（Apple Developer ID）と、Windows のコード署名は未対応。
- Linux の配布形態が未確定。
