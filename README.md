# XRiftApp

Servo を中核にした XRift のネイティブクライアントです。このリポジトリはビルド済みアプリの配布用で、アプリ本体のソースコードは公開していません。

> [!IMPORTANT]
> 開発中のため、動作しない機能や未確認の環境があります。使う前に [既知の制限](docs/known-limitations.md) を確認してください。

## ダウンロード

[最新リリース](https://github.com/WebXR-JP/XRiftApp/releases/latest) から、使う OS のファイルを取得してください。各リリースには `SHA256SUMS.txt` が付きます。OS によっては、公開後に同じリリースへ追加されることがあります。

| OS | ファイル | 起動 |
| --- | --- | --- |
| Windows 10/11 (x64) | `XRiftApp-<version>-windows-x64.zip` | 展開して `XRiftApp.exe` を実行 |
| macOS 13 以降 (Apple Silicon) | `XRiftApp-<version>-macos-arm64.dmg` | `XRiftApp.app` を Applications へ移して起動 |
| Linux (x64, Wayland) | `XRiftApp-<version>-linux-x64.tar.gz` | 展開して `XRiftApp` を実行 |

起動すると XRift（`https://app.xrift.net/`）が開きます。

### Windows

zip を展開し、`XRiftApp.exe` を実行します。実行ファイルはコード署名していないため、SmartScreen の警告が出たら「詳細情報」→「実行」を選びます。VR で使うには OpenXR ランタイム（Meta Quest Link、SteamVR など）が必要です。

### macOS

dmg を開いて `XRiftApp.app` を Applications に移し、起動します。公証を受けていないため、初回起動時に「壊れているため開けません」と表示されることがあります。これはファイルの破損ではなく、署名の信頼性によるものです。Applications へ移してから次を実行してください。

```sh
xattr -dr com.apple.quarantine /Applications/XRiftApp.app
```

ダウンロード自体が壊れていないかは、リリースの `SHA256SUMS.txt` と dmg の SHA256 を照合して確認できます。

```sh
shasum -a 256 XRiftApp-<version>-macos-arm64.dmg
```

macOS 版は窓での表示のみで、VR には対応していません。

### Linux

tar.gz を展開して `XRiftApp` を実行します。Ubuntu 24.04 以降（glibc 2.39 以上）が目安です。GStreamer と OpenXR ローダーは同梱していないため、アーカイブ内の `README.txt` にあるコマンドで導入してください（Ubuntu は `libopenxr-loader1`、`gstreamer1.0-plugins-*`、`gstreamer1.0-nice`、`gstreamer1.0-pipewire`、`ca-certificates`）。Wayland を推奨します。X11 / XWayland では視点操作（Pointer Lock）ができません。NixOS では素のバイナリは動かないため、nix-ld かソースからのビルドが必要です。チャットの読み上げには `speech-dispatcher` が必要です。

## 対応状況

| 環境 | 窓 | VR |
| --- | --- | --- |
| Windows 10/11 x64 | 動作 | Meta XR Simulator で確認（実機 HMD は未確認） |
| macOS 13 以降 (Apple Silicon) | 動作 | 未対応 |
| Linux x64 (Wayland) | 動作 | WiVRn + PICO 4 Ultra で確認 |

詳しい制限は [docs/known-limitations.md](docs/known-limitations.md) にまとめています。

## 不具合報告

[Issues](https://github.com/WebXR-JP/XRiftApp/issues) へ報告してください。次の情報があると助かります。

- XRiftApp のバージョン（Releases のタグ）
- OS、GPU、ドライバのバージョン
- 使っている OpenXR ランタイムと HMD
- 再現手順と、期待した動作・実際の動作
- 起動したターミナルに出たログ（個人情報は伏せてください）

## ソースコードとライセンス

アプリ本体のソースコードは公開していません。Servo への変更は [WebXR-JP/servo](https://github.com/WebXR-JP/servo) の `xrift` ブランチで公開しています。

バイナリに含まれる第三者ソフトウェアとライセンスは [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) を参照してください。ライセンス全文は各リリースの `licenses/` に同梱します。
