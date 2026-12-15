# RE:Doxから設定を受け取る処理の見直し

[初期の比較](JsonParserPerformance.md)で、解析後に設定値を取り出す処理にも時間がかかると分かりました。RE:Doxは1.0.3のまま、C#のラッパーとC++側の受け取り方を変えました。

## 変更したこと

- UTF-8のデータをそのまま渡し、文字列への変換を省きました。
- [NumericParameterLayout](../../External/REDoxWrapper/NumericParameterLayout.cs) でJSONを一度走査し、C++の構造体に合う順番で数値を並べました。
- 同じ文書から再取得するときは、検証済みの数値配列を使い回しました。

## AI設定30項目の計測

2026年11月9日、各21標本の中央値です。単位はµsです。

| 処理 | 変更前 | 変更後 |
| --- | ---: | ---: |
| 解析して初めて値を取得 | 8.344 | 2.848 |
| 同じ文書から一括で再取得 | 7.343 | 0.051 |

再取得の差にはキャッシュの効果が含まれます。この比較ではRE:Dox側だけにキャッシュを追加したため、[3方式で条件をそろえた比較](JsonParserMatchedOptimization.md)も行いました。

[全ケースの表](JsonParserResults/2026-11-09-wrapper-optimized/table.md) · [集計CSV](JsonParserResults/2026-11-09-wrapper-optimized/native-summary.csv) · [ラッパーのテスト](../../Tools/RedoxWrapperTests/README.md) · [実行手順](../../Tools/JsonParserBenchmark/README.md)
