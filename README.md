
# Flutter Counter Demo

このリポジトリは、Flutter公式テンプレート「カウンターアプリ」をベースにしたマルチプラットフォーム対応のサンプルプロジェクトです。

## プロジェクト概要
Flutterの基本構造を学ぶためのサンプル。ボタンを押すとカウントが増えるUIを持ち、Android/iOS/Web/Windows/macOS/Linuxに対応しています。

## ディレクトリ・ファイル詳細

- `lib/main.dart` : アプリのメインロジック。Materialデザインを用いたカウンター画面を実装。
- `test/widget_test.dart` : カウンター機能のウィジェットテスト。ボタン押下でカウントが増えることを検証。
- `pubspec.yaml` : プロジェクトの依存関係・メタ情報・Flutter設定。
- `analysis_options.yaml` : Dart/Flutterの静的解析ルール設定。
- `android/` : Android向けビルド・設定ファイル群（Gradle, Manifest等）。
- `ios/` : iOS向け設定ファイル群（Info.plist等）。
- `web/` : Web向けリソース（HTML, アイコン等）。
- `windows/`, `macos/`, `linux/` : 各OS向けネイティブ設定・起動ファイル。

## 主要ファイル内容まとめ（コミット文例）

1. `main.dart` : カウンターUIとロジックを実装。ボタンで数値が増加。
2. `widget_test.dart` : カウンターの初期値と増加動作をテスト。
3. `pubspec.yaml` : Flutter依存・アイコン・テスト・Lint設定を記述。

## 推奨リポジトリ名
**flutter_counter_multiplatform_demo**

---
このREADMEは自動生成されました。各ファイルの詳細やFlutterの学習に役立ててください。
