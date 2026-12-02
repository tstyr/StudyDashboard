# Study Dashboard
Windowsデスクトップアプリケーションです。

## ダウンロード

最新版は [Releases](../../releases) からダウンロードできます。

各リリースの Assets から Windows x64 向けの配布ファイルを選んでください。

## 機能

### 🎯 Focus Timer (勉強タイマー)
- ポモドーロテクニック対応
- 25分の集中時間と5分の休憩時間
- 進捗バー表示
- 開始/一時停止/リセット機能

### 📊 Session Stats & Analysis (勉強時間の推移)
- 今日のセッション数と総時間
- 週間統計とトレンドグラフ
- 目標達成率の表示
- 14日間の集中時間推移

### 🎵 Sound Player (サウンドプレイヤー)
- YouTube、Spotifyのリンクをブラウザーで開く。直接再生できる音声URLはアプリ内で再生。
- 音量調整機能
- プリセット音楽（Lo-Fi、雨音など）
- 外部プレイヤーとの連携

### 🎶 Audio Visualizer (オーディオスペクトログラム)
- リアルタイム音声可視化
- 感度とアップデート速度調整
- 32バンドスペクトラム表示
- Windowsの再生デバイスからシステム音声を取り込む

### ✅ Today's Tasks (今日のタスク)
- タスクの追加・完了管理
- 進捗統計表示
- チェックボックス形式
- 残りタスク数表示

### 💻 System Status (システムステータス)
- CPU使用率とメモリ使用量
- ACPI 温度センサー（Windows が提供する環境のみ）
- 取得不可の項目は `N/A`。GPU使用率とネットワーク転送速度の実測は未対応。
- 現在時刻表示
- リアルタイム更新

## 特徴

### 🎨 デザイン
- 半透明の黒背景
- モダンなUI/UX
- 視認性の高いコントラスト

### 🖱️ インタラクション
- 全ウィジェットがドラッグ可能
- 右下角でサイズ変更
- 右クリックメニュー対応
- ESCキーで終了

## 必要な環境

- Windows 10/11
- ソースからビルドする場合は .NET 8 SDK 以降

## インストール・実行

1. リポジトリをクローン
```bash
git clone https://github.com/tstyr/StudyDashboard.git
cd StudyDashboard
```

2. プロジェクトをビルド
```bash
dotnet build StudyDashboard.sln -c Release
```

3. アプリケーションを実行
```bash
dotnet run --project StudyDashboard/StudyDashboard.csproj
```

または Visual Studio で `StudyDashboard.sln` を開いて実行

## 使用技術

- **WPF** - UIフレームワーク
- **NAudio** - オーディオ処理
- **LibVLCSharp / VideoLAN.LibVLC.Windows** - メディア再生
- **System.Management** - システム情報取得

## 操作方法

- **ドラッグ**: ウィジェットをマウスで左クリックしながら移動
- **リサイズ**: ウィジェットの右下角を左クリックしながらドラッグ
- **終了**: ESCキーを押す
- **リセット**: 右クリックメニューから位置をリセット

## カスタマイズ

各ウィジェットは独立しており、必要に応じて機能を追加・変更できます。

- タイマー時間の変更: `FocusTimerWidget.xaml.cs`
- 統計データの保存: `SessionStatsWidget.xaml.cs`
- 音楽プリセットの追加: `SoundPlayerWidget.xaml.cs`

## ライセンス

MIT License
