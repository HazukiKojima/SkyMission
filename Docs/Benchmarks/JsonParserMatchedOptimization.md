# 3方式で取得方法とキャッシュの条件をそろえた比較

[ラッパーの改善](RedoxWrapperOptimization.md)で大きな差が出た理由を調べるため、どの方式でもJSONを一度走査して値を配列に保存し、次回からその配列を使いました。

## AI設定30項目の計測

2026年11月9日、C++ Releaseで3プロセス×7標本を計測しました。表は1回あたりの中央値で、単位はµsです。

| 処理 | RE:Dox | System.Text.Json | nlohmann/json |
| --- | ---: | ---: | ---: |
| 解析して初めて値を取得 | 2.664 | 4.265 | 10.321 |
| 保存済みの配列から再取得 | 0.049 | 0.049 | 0.030 |
| 解析済みの文書から個別に検索 | 6.765 | 3.019 | 1.144 |

配列を使った再取得では、RE:DoxとSystem.Text.Jsonの差がなくなりました。前の比較で見られた差には、取得済みの値を再利用した効果が大きく表れています。

## ゲーム起動時との違い

この比較ではファイルの読み込みやDLLの初期化を除いています。RE:DoxとSystem.Text.JsonはNative AOT経由、nlohmann/jsonはC++からの直接呼び出しです。起動時の処理を含めた結果は[ゲーム設定一式の比較](SceneSettingsLoading.md)にまとめています。

[全ケースの表](JsonParserResults/2026-11-09-matched-optimized/table.md) · [集計CSV](JsonParserResults/2026-11-09-matched-optimized/native-summary.csv) · [入力と環境の記録](JsonParserResults/2026-11-09-matched-optimized/) · [実行手順](../../Tools/JsonParserBenchmark/README.md)
