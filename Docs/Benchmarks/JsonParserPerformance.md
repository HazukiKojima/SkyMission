# JSONの解析と設定値の取得を分けて比較する

C++から3つのライブラリを使い、JSONの解析にかかる時間と、ゲームが必要とする値の取得まで含めた時間を比較しました。

## 初期実装での結果

2026年11月9日にC++のReleaseビルドで測定しました。数値は21標本の中央値で、単位はµsです。各行で同じ処理を横に比較できます。

| 処理 | RE:Dox | System.Text.Json | nlohmann/json |
| --- | ---: | ---: | ---: |
| 設定24ファイルの解析と破棄 | 13.682 | 30.320 | 122.171 |
| AI設定の解析と30項目の取得 | 9.080 | 5.152 | 10.746 |
| 解析済みのAI設定から30項目を一括取得 | 7.572 | 2.883 | 1.060 |

設定ファイルの解析ではRE:Doxが最も短く、AI設定の値を取り出すところまで含めるとSystem.Text.Jsonが最も短くなりました。そこで、次に[ゲーム側で値を受け取る処理](RedoxWrapperOptimization.md)を見直しました。

RE:DoxとSystem.Text.JsonはNative AOTのDLL経由で呼び出し、nlohmann/jsonはC++から直接使いました。ファイルをディスクから読む時間は含みません。

[全ケースの表](JsonParserResults/2026-11-09/table.md) · [集計CSV](JsonParserResults/2026-11-09/native-summary.csv) · [入力と環境の記録](JsonParserResults/2026-11-09/) · [実行手順](../../Tools/JsonParserBenchmark/README.md)
