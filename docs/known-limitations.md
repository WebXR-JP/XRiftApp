# 既知の制限

最終更新: 2026-12-09（v0.1.0 準備時点）。実装が進むと内容が変わります。

## すべての OS

- **描画**: 左右の目に同じ画像を提示します（真のステレオ表示は未対応）。XR 表示の MSAA は未対応です。
- **WebGPU**: 既定で無効です。ワールドは WebGL2 で描画します。
- **性能**: 最適化は未着手です。ワールドによってはフレームレートが足りません。
- **自動更新**: ありません。新しいバージョンは Releases から取得してください。
- **コード署名**: Windows の実行ファイルと macOS のアプリは署名・公証を受けていません。

## VR・入力

- XR コントローラ入力は Linux（WiVRn + PICO 4 Ultra）で確認済みです。Windows の実機 HMD では未確認です。スティック押し込みは未確認です。
- フルトラッキング用の追加トラッカーは、OpenXR の `XR_MNDX_xdev_space` に対応したランタイム（Monado、WiVRn）でのみ使えます。
- Pointer Lock（マウスでの視点操作）は macOS と Linux（Wayland）で動作します。Windows 実機では未確認で、Linux の X11 / XWayland では使えません。
- リモートデスクトップ（Moonlight など）経由では、マウスモードを「相対（capture / games）」にしないと視点が回りません。
- Gamepad API は無効です。

## 音声・画面共有

- 音声出力、WebRTC、マイク入力は GStreamer で動作します。実マイクの音を LiveKit 経由で別クライアントに届ける確認は未実施です。
- 画面共有は Linux（Wayland + PipeWire）のみ対応です。映像のみで、音声は共有されません。Windows / macOS は未実装です。
- チャットの読み上げ（TTS）は macOS と Linux に対応しています。Windows は未実装です。Linux は `speech-dispatcher` が必要で、停止中は読み上げが無効になります。

## OS ごとの制限

### Windows

- Meta XR Simulator での確認のみで、PICO 4 Ultra / SteamVR などの実機 HMD では未確認です。
- ログイン状態の永続化（資格情報ストア）は実機で未確認です。

### macOS

- Apple Silicon のみです。
- VR には対応していません（窓での表示のみ）。
- 公証を受けていないため、初回起動時に「壊れているため開けません」と表示されることがあります。Applications へ移してから `xattr -dr com.apple.quarantine /Applications/XRiftApp.app` を実行してください。

### Linux

- 配布バイナリは glibc 2.39 以上（Ubuntu 24.04 でビルド）を前提にしています。NixOS では nix-ld を使うか、ソースからビルドしてください。
- GStreamer と OpenXR ローダーは同梱していません。アーカイブ内の `README.txt` に従って導入してください。
- Wayland を推奨します。X11 / XWayland では Pointer Lock が成立しません（Xvfb + Mesa での起動自体は確認済み）。
- 画面共有は Wayland + PipeWire の環境でのみ動作します。
- ファイル選択は XDG Desktop Portal 経由です。ダイアログはアプリの窓に対してモーダルになりません。
