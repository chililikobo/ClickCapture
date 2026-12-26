# ClickCapture

[![Latest Release](https://badgen.net/github/release/chililikobo/ClickCapture)](https://github.com/chililikobo/ClickCapture/releases/latest)
[![Downloads](https://badgen.net/github/assets-dl/chililikobo/ClickCapture)](https://github.com/chililikobo/ClickCapture/releases/latest)
[![License](https://badgen.net/badge/license/Free%20%2F%20Commercial/purple)](#editions--licensing)
[![Platform](https://badgen.net/badge/platform/Windows%2011%20%2F%20Server%202025/black)](https://chililikobo.github.io/en/clickcapture.html)

[English](#english) | [日本語](#日本語)

---

## English

ClickCapture is a lightweight resident utility for Windows that automatically captures and saves screenshots in conjunction with left-click mouse operations. It allows you to effortlessly record your operational workflow as images.

![ClickCapture Demo](https://chililikobo.github.io/img/ClickCapture_ani.gif)

### Key Features
- **Automatic Capture Linked to Left-Clicks**: Detects left mouse clicks and automatically saves images.
- **Capture Modes**: Select between **Active Window Only** or **Entire Screen**.
- **Rectangular Area Capture**: Capture a specific rectangular area by dragging the mouse while holding down the **Ctrl** key.
- **Skip Duplicate Images**: Skips saving if there is no change on the screen, preventing folder clutter.
- **Start minimized with Windows**: Can be configured to run automatically in the background when the OS boots.
- **Native AOT Compiled**: Designed to run standalone with no external dependencies (no .NET runtime required).

### 💡 The 2-Minute AI Documentation Workflow
Stop wasting hours organizing screenshots and writing guides manually. Combine ClickCapture with any multimodal AI to automate your entire documentation pipeline:
1. Run ClickCapture and click through your software installer or setup flow.
2. Feed all auto-captured screenshots directly into any AI assistant.
3. Ask AI: *"Generate a step-by-step setup manual with parameter tables based on these images."* -> **Done in under 2 minutes!**

### Quick Start
1. Place `ClickCapture.exe` in any folder and run it.
2. Select your preferred Capture Target Area. You can toggle capture ON/OFF at any time using the hotkey (**F8** or **F9**).
3. With the capture function ON, left-clicking saves an image. You can also capture a specific rectangular area by dragging the mouse while holding down the **Ctrl** key.
4. Images are saved in the `Capture` folder in the same directory by default (you can change the save folder in settings). Double-click a preview thumbnail to open it in your default viewer, or right-click to copy it to the clipboard.

### Editions & Licensing
- **Free Edition**: Available for free. There is no functional difference from the Pro Edition.
- **Pro Edition**: Activated by purchasing a paid license key.
- **Important**: On domain-joined PCs (such as corporate PCs), the Free Edition is limited to a trial of 20 captures per session (resets upon restarting the app). A Pro Edition license is required for continuous unlimited usage.

### Terms & Disclaimer
- **License**: Provided as Free and Pro Editions. Secondary distribution is prohibited.
- **Data Privacy**: No external transmission of captured data (excluding license validation).
- **Warranty**: Provided "As-Is". The author assumes no responsibility for any damages resulting from the use of this software.

### Credits (External Libraries)
This application incorporates open-source components. For detailed copyright notices and license agreements, refer to [ThirdPartyNotices.md](ThirdPartyNotices.md).

### Links & Contact
- **Developer**: chilili kobo
- **Website**: [https://chililikobo.github.io/en/](https://chililikobo.github.io/en/)
- **X (Twitter)**: [@chililikobo](https://x.com/chililikobo)
- **Email**: chilili.kobo@gmail.com

---

## 日本語

ClickCapture（クリック・キャプチャ）は、マウスの「左クリック」操作に連動して、自動的に画面キャプチャを取得・保存するWindows向けの常駐型ユーティリティです。意識することなく、操作の流れをすべて画像として記録できます。

### 主な機能
- **左クリック連動の自動キャプチャ**: マウスの左クリックを検知し、自動的に画面を画像として保存します。
- **キャプチャモード**: **アクティブウィンドウのみ（Active Window Only）**、または**フルスクリーン（Entire Screen）** から選択可能。
- **矩形範囲キャプチャ**: **Ctrl** キーを押しながらマウスでドラッグすることで、任意の矩形範囲を切り取ってキャプチャできます。
- **重複画像のスキップ**: 画面に変化がない場合は保存をスキップし、不要な画像でフォルダが溢れるのを防ぎます。
- **Windows起動時に常駐させる（Start minimized with Windows）**: OS起動時にバックグラウンドで自動起動させることができます。
- **Native AOT コンパイル**: 単体動作するように設計されており、.NETランタイムなどの追加インストールは不要です。

### 💡 2分で終わるAIドキュメント作成ワークフロー
スクショの整理や手動での手順書作成に何時間も費やす必要はありません。ClickCaptureと任意のマルチモーダルAIを組み合わせることで、ドキュメント作成の全工程を劇的に効率化できます：
1. ClickCaptureを起動し、インストーラーやセットアップ手順をポチポチ操作して進める。
2. 自動保存されたスクリーンショット群をそのまま任意のAIに投入する。
3. AIに指示する：*「これらの画像をもとに、パラメータ表付きのステップバイステップのセットアップ手順書を作成して」* -> **たった2分足らずで完了！**

### 使い方
1. 任意のフォルダに `ClickCapture.exe` を配置して起動します。
2. 好みのキャプチャ対象エリアを選択します。ホットキー（**F8** または **F9**）を押すだけで、いつでも即座にキャプチャ機能のON/OFFを切り替えられます。
3. キャプチャ機能がONの状態で左クリックを行うと画像が保存されます。また、**Ctrl** キーを押しながらマウスでドラッグすると、指定した矩形範囲を切り取ってキャプチャできます。
4. 画像は既定で実行ファイルと同じ場所にある `Capture` フォルダに自動作成・保存されます（保存先フォルダーは設定から変更可能です）。プレビュー画像をダブルクリックすると既定のビューワーで開き、右クリックするとクリップボードにコピーできます。

### エディションとライセンス
- **Free Edition**: 無料で利用可能。Pro版との機能差はありません。
- **Pro Edition**: 有料ライセンスキーの購入・認証が必要です。
- **重要**: ドメイン参加PC（企業PCなど）では、Free Editionは1セッションにつき20枚までの無料お試し制限が適用されます（アプリ再起動で再度試用可能）。継続して無制限に利用するにはPro Editionライセンスの購入・認証が必要です。

### 利用規約・免責事項
- **ライセンス**: Free Edition および Pro Edition として提供。二次配布は原則禁止します。
- **外部通信**: 取得した情報を外部に送信することはありません（ライセンス認証時を除く）。
- **免責事項**: 本ソフトウェアは「現状有姿（As-Is）」で提供され、使用により生じた一切の損害について作者は責任を負いません。

### 外部ライブラリ（クレジット）
本ソフトウェアはオープンソースコンポーネントを使用しています。各コンポーネントの著作権表示およびライセンス条文の詳細は [ThirdPartyNotices.md](ThirdPartyNotices.md) をご参照ください。

### リンク・連絡先
- **制作者**: chilili kobo
- **ウェブサイト**: [https://chililikobo.github.io/](https://chililikobo.github.io/)
- **X (旧Twitter)**: [@chililikobo](https://x.com/chililikobo)
- **メール**: chilili.kobo@gmail.com
