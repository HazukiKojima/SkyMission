# RE:Doxラッパーのテスト

[ゲームで使っているC#のコード](../../External/REDoxWrapper/REDoxApi.cs)をテスト用プロジェクトに組み込み、C++に公開する関数を関数ポインター経由で呼び出します。

[.NET 10 SDK](../../Docs/Guide.md#初回ビルドと起動) を用意し、リポジトリ直下で実行してください。

```powershell
dotnet run --project Tools/RedoxWrapperTests/RedoxWrapperTests.csproj -c Release -- .
```

## 確認すること

- 項目の順序や配列の長さ、日本語の文字列を正しく扱えるか
- 値が欠けていたり不正だったりするとき、出力先に途中の結果が残らないか
- 複数の文書を同時に読み込んでも、キャッシュや文書の参照が混ざらないか

[テストコード](Program.cs) · [ゲーム側の読み込み処理と計測結果](../../Docs/Benchmarks/RedoxWrapperOptimization.md)
