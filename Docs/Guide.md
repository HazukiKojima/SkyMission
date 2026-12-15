# SkyMission 開発・操作ガイド

[作品紹介](../README.md) · [操作](#操作) · [初回ビルドと起動](#初回ビルドと起動) · [配布用ZIPの作成](#配布用zipの作成)

配布版はZIPをすべて展開し、直下の `SkyMission.exe` を起動してください。SDKやGameInputの追加インストールは不要です。WindowsのNエディションでは音声処理に [Media Feature Pack](https://support.microsoft.com/en-us/windows/experience/platform-variants/media-feature-pack-for-windows-n) が必要です。

## 操作

ゲームパッドはXbox、DualShock 4、DualSenseに対応しています。

| 操作 | キーボード・マウス | Xbox | PlayStation |
| --- | --- | --- | --- |
| 開始・ゲームオーバー後の再挑戦・クリア後のタイトル復帰 | Enter | A | × |
| 演出のスキップ（敗北時を除く） | Enter | Menu | OPTIONS |
| ピッチ・旋回 | W / S・A / D | 左スティック | 左スティック |
| ヨー | Q / E | LB / RB | L1 / R1 |
| 加速・減速 | Ctrl / Space | RT / LT | R2 / L2 |
| ハイG旋回 | Ctrl + Space | RTとLTを深く押す | R2とL2を深く押す |
| 機関砲 | 左クリック長押し | A長押し | ×長押し |
| 対艦ミサイル（空母のロック後） | 右クリック | B | ○ |
| 目標の切り替え | Tab | Y短押し | △短押し |
| 目標を注視 | Z長押し | Y長押し | △長押し |
| 見回し | ホイールを押しながらマウス移動 | 右スティック | 右スティック |

ゲームパッドの目標操作は0.3秒以上押すと注視に切り替わります。注視を解除すると通常の視点に戻ります。

<details>
<summary>表示の切り替えと振動の調整</summary>

- **Shift + Enter** でウィンドウと全画面を切り替えます。
- **F6** で通常表示、空・雲・海・艦船のみ、空・雲・海のみの順に切り替えます。撮影中もミッションは進みます。
- **F3** はDebugビルドで衝突判定の範囲を表示します。
- [振動設定](../Assets/Combat/rumble.json)の `lowFrequency` と `highFrequency` は0〜1で調整します。両方を0にすると、その効果の振動を停止できます。変更後はゲームを再起動してください。

</details>

## 初回ビルドと起動

Windows 10 / 11（x64）で、次の環境を用意します。

- Visual Studio 2026の「C++によるデスクトップ開発」とMSVC v145
- Windows SDK 10.0.26100.0以降
- .NET 10 SDK 10.0.100以降とNative AOT用のC++ビルドツール

1. Visual Studioで [SkyMission.slnx](../SkyMission.slnx) を開きます。不足するコンポーネントはVisual Studio Installerで [.vsconfig](../.vsconfig) をインポートして確認できます。
2. スタートアッププロジェクトを `SkyMission`、構成を `Debug | x64` または `Release | x64` にしてF5で起動します。

初回はNuGetの依存関係を復元し、RE:Dox用のコード生成とNative AOTのDLL作成を行います。SDKの選択は [global.json](../global.json) で指定しています。リポジトリ直下で `dotnet --version` を実行すると使用中のSDKを確認できます。

<details>
<summary>Developer PowerShellからビルドする場合</summary>

リポジトリ直下で、必要な構成のコマンドを実行します。

```powershell
MSBuild SkyMission.slnx /restore /p:RestorePackagesConfig=true /m /p:Configuration=Debug /p:Platform=x64
MSBuild SkyMission.slnx /restore /p:RestorePackagesConfig=true /m /p:Configuration=Release /p:Platform=x64
```

出力先は `x64/Debug` または `x64/Release` です。

</details>

## 配布用ZIPの作成

```powershell
powershell -NoProfile -File .\Tools\Distribution\Package.ps1
```

[配布スクリプト](../Tools/Distribution/Package.ps1) がRelease版をビルドし、`artifacts/distribution/日時/` に配布フォルダーと `SkyMission.zip` を作ります。ビルド済みのRelease版を使うときは `-SkipBuild` を指定します。

## 開発資料

- [設定ファイル一覧](Design/GameplaySettings.md) · [演出の流れ](Design/Cinematic.md) · [画面表示](Design/VintageHud.md)
- [描画の負荷と計測](Design/RenderingPerformance.md) · [コード規約](Design/ShaderWarningsAndCodeStyle.md)
- [RE:Doxラッパーのテスト](../Tools/RedoxWrapperTests/README.md) · [設定読み込みの比較](../Tools/SceneSettingsBenchmark/README.md)
