# ゲーム設定一式の読み込みを比較する

[FlightSceneLoader](../../Game/Scene/FlightSceneLoader.cpp) と音声設定の読み込みを、RE:Doxとnlohmann/jsonで比較するツールです。[過去の計測結果](../../Docs/Benchmarks/SceneSettingsLoading.md)も参照できます。

## 実行前の注意

現行のローダーは振動設定も読み込みます。[Run.ps1](Run.ps1) の `$sources` に [Game/Settings/RumbleSettings.cpp](../../Game/Settings/RumbleSettings.cpp) が含まれていないため、実行前にこのファイルをビルド対象に追加する必要があります。

## 実行手順

[ゲームのビルド環境](../../Docs/Guide.md#初回ビルドと起動)とPythonを用意し、ゲームの依存パッケージを復元します。リポジトリ直下で次の順に実行します。

```powershell
./Tools/JsonParserBenchmark/RunBenchmark.ps1 -FairOptimized -OutputDirectory x64/JsonParserFairBenchmark
./Tools/SceneSettingsBenchmark/Run.ps1 -ProcessRuns 5
```

1行目はnlohmann/json 3.12.0のヘッダーを準備するために使います。すでに `x64/JsonParserFairBenchmark/deps/json.hpp` がある場合は2行目から実行できます。スクリプトはヘッダーのSHA-256を照合します。

## 結果の読み方

- 初回は各プロセスの `first_load_us`、反復は `summary.csv` を確認します。5プロセスの場合、反復は各7標本、計35標本です。
- 両方式で読み取った値を別途記録し、ハッシュが一致しない場合は計測を中止します。
- `-Prepared` を付けると、空のJSON文書を一度処理してから初回の時間を測ります。準備時間は `preparation_us` に分けて記録します。通常の初回計測と混ざらないよう `-OutputDirectory` で保存先を分けてください。
