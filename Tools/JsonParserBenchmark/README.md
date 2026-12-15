# JSONの読み込み時間を比較する

RE:Dox、System.Text.Json、nlohmann/jsonをC++から呼び出して計測します。ゲーム全体の設定を読み込む場合は[シーン設定の比較ツール](../SceneSettingsBenchmark/README.md)を使います。

## 実行方法

[ビルド環境](../../Docs/Guide.md#初回ビルドと起動)を用意し、リポジトリ直下で実行します。初回はnlohmann/json 3.12.0のヘッダーを取得し、SHA-256を確認します。

次の例では3方式でキャッシュの条件をそろえて計測し、結果を集計します。

```powershell
./Tools/JsonParserBenchmark/RunBenchmark.ps1 -FairOptimized -OutputDirectory x64/JsonParserFairBenchmark
./Tools/JsonParserBenchmark/Summarize.ps1 -InputDirectory x64/JsonParserFairBenchmark -OutputDirectory x64/JsonParserFairBenchmark/summary
```

## 比較条件の選び方

| オプション | 計測内容 |
| --- | --- |
| 指定なし | [基本の比較](../../Docs/Benchmarks/JsonParserPerformance.md) |
| `-IncludeGameOptimized` | [ゲーム用のラッパー](../../Docs/Benchmarks/RedoxWrapperOptimization.md)を追加 |
| `-FairOptimized` | [3方式で取得方法とキャッシュを統一](../../Docs/Benchmarks/JsonParserMatchedOptimization.md) |
| `-ManagedSupplement` | .NET内部の処理も別プロセスで計測 |

`-IncludeGameOptimized` と `-FairOptimized` は同時に使えません。条件ごとに出力先を分けると、以前の結果を残せます。

## 結果の見方

既定では3プロセスで各7標本を取得します。`native-summary.csv` の `MedianUs` は1回あたりの処理時間の中央値（µs）です。ファイルの読み込み時間は含みません。
