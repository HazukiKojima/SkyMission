# 敵機AIの設定で比べたJSONの読み込み時間

[敵機AIの設定ファイル](../Assets/Aircraft/F4U4Corsair/aiParameters.json)を使って、C++から30項目の数値を取り出す時間を測りました。特に知りたかったのは、初めて値を読むときと、同じ値を繰り返し使うときで、どの処理に時間がかかるかです。

## 計測結果

1回あたりの処理時間の中央値です。単位はマイクロ秒（µs）で、値が小さいほど短時間で処理できています。

| 処理 | RE:Dox | System.Text.Json | nlohmann/json |
| --- | ---: | ---: | ---: |
| JSONの解析と破棄 | 3.164 | 8.378 | 44.021 |
| JSONの解析と30項目の初回取得 | 5.004 | 10.644 | 46.538 |
| 解析済みの文書から30項目を個別に検索 | 6.446 | 9.309 | 1.310 |
| 保存済みの配列から30項目を一括取得 | 0.047 | 0.047 | 0.029 |

## 結果から分かったこと

解析から初回取得までの時間はRE:Doxが最も短く、解析済みの文書を個別に検索するときはnlohmann/jsonが最も短くなりました。

3方式に共通して効果が大きかったのは、同じ設定を使うたびにキーを検索する手間を省くことです。ゲーム側でも、[C#で数値を配列にまとめ](../External/REDoxWrapper/NumericParameterLayout.cs)、[C++の構造体に一括で取り込んでいます](../Engine/Interop/Redox/JsonParametersLoader.h#L28-L46)。

## 計測条件

2026年12月16日、Ryzen 5 5600X、Windows x64、C++の最適化あり（`/O2`）で計測しました。各方式とも3プロセスで7標本ずつ、計21標本を取得しました。

RE:DoxとSystem.Text.JsonはNative AOTのDLL経由、nlohmann/jsonはC++から直接呼び出しています。3方式で配列の作り方と再利用の条件をそろえました。ファイルの読み込みやDLLの初期化は含まないため、この結果だけではゲームの起動時間は比較できません。

[計測手順](../Tools/JsonParserBenchmark/README.md) · [比較コード](../Tools/JsonParserBenchmark/NativeBenchmark.cpp) · [開発ガイド](README.md)
