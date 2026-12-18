# BetterPageControll

[![Build](https://github.com/denpadokei/BetterPageControll/actions/workflows/build.yml/badge.svg)](https://github.com/denpadokei/BetterPageControll/actions/workflows/build.yml)

Beat Saber 1.47.0 のプレイリスト画面を、1.29.1 相当のグリッド表示に戻す HarmonyX パッチです。6 列・縦スクロールのレイアウトに戻し、プレイリストが多いときにページドットが反応しなくなる問題を回避します。

## 機能

- プレイリストを 1.29.1 と同じ **6 列** で表示
- **縦方向のみ**スクロールし、横スクロールを無効化
- プレイリストが多いときに **PageControl のページドットが反応しなくなる問題**を回避
- ゲーム本体のファイルは変更せず、HarmonyX で実行時にレイアウト計算だけを差し替え
- 設定 UI や設定ファイルは持たない

1.47.0 ではプレイリストの `GridView` が「7 列（表示 6 列）」でシリアライズされ、`AnimateOpen` がビューポートを横方向にも広げます。その結果、透明な `ContentInteractionArea` が `PageControl` の領域まで覆い、ページドットのポインター判定を妨げることがあります。本 MOD は次の 3 点を 1.29.1 の計算に戻します。

1. `AnnotatedBeatmapLevelCollectionsGridView.SetData` の Prefix で、`GridView` の `_columnCount` と `_visibleColumnCount` を 1.29.1 と同じ 6 に設定
2. `AnnotatedBeatmapLevelCollectionsGridViewAnimator.GetContentXOffset` の Prefix で常に 0 を返し、横スクロールを無効化
3. `AnimateOpen` の Prefix で一時的に `_columnCount = _visibleColumnCount`、`_padding = 0` にして 1.29.1 と同じ幅・高さで開き、Postfix で元の値に戻す（1.47.0 の幅は `(2 * columnCount - visibleColumnCount) * cellWidth` で計算されるため、`visibleColumnCount * cellWidth` になる）

初回のレイアウト適用時に、`Logs/_latest.log` へ次のようなログを 1 回だけ出力します。

```text
[BetterPageControll] Legacy playlist grid: 6 columns (grid width ..., cell width ...).
```

## 動作環境

| 項目 | 内容 |
| --- | --- |
| Beat Saber | 1.47.0 |
| 依存 MOD | BSIPA ^4.3.6 |

> 1.47.0 専用です。他のバージョンでは `GridView` / アニメーターの private フィールド名やレイアウトが異なるため、動作しない可能性があります。

## インストール

1. Beat Saber を 1.47.0 に合わせる (BSManager などのバージョン管理ツールを推奨)
2. BSIPA をインストールする
3. GitHub Actions の **Build** ワークフローの Artifact (`BetterPageControll`) をダウンロードし、`Plugins` フォルダをゲームフォルダへ上書きコピーする

Artifact の中身は `Plugins/BetterPageControll.dll` と `Plugins/BetterPageControll.pdb` です。`BetterPageControll.pdb` はデバッグ用で、通常のプレイには不要です。配布用に zip 化する場合の名前は `BetterPageControll-0.0.1-bs1.47.0.zip` です。

## ビルド

```powershell
git clone https://github.com/denpadokei/BetterPageControll.git
cd BetterPageControll
dotnet build .\BetterPageControll\BetterPageControll.csproj -c Release
```

`GameDirectory` に Beat Saber のインストール先を設定すると、ゲームの参照アセンブリを解決できます。`BetterPageControll/BetterPageControll.csproj.user` に書く場合は Git 管理外のローカル設定になります。

```xml
<?xml version="1.0" encoding="utf-8"?>
<Project ToolsVersion="Current" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <PropertyGroup>
    <GameDirectory>D:\BeatSaber\BSManager\BSInstances\1.47.0</GameDirectory>
  </PropertyGroup>
</Project>
```

GitHub Actions の `build.yml` が push ごとに Release ビルドし、`BetterPageControll/bin/Release/Artifact` を Artifact としてアップロードします。手動実行は GitHub の **Actions** タブ → **Build** → **Run workflow** から行えます。

## ライセンス

ライセンスファイルはありません。

本 MOD は非公式の MOD であり、Beat Games / Beat Saber とは関係ありません。導入は自己責任で行ってください。
