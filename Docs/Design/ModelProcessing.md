# 3Dモデルの読み込み

同じモデルを次回起動時にも使うため、変換に時間がかかる形状データをファイルに保存しています。

## 初めて読み込むとき

1. [ModelImporter](../../Engine/Resources/Mesh/ModelImporter.cpp) がAssimpを使ってFBXを読み込みます。
2. [ModelGeometry](../../Engine/Resources/Mesh/ModelGeometry.cpp) が頂点や各パーツの位置を計算します。[ModelLod](../../Engine/Resources/Mesh/ModelLod.cpp) では遠くから描くための簡略化した形状も作ります。
3. [Model](../../Engine/Resources/Mesh/Model.cpp) がテクスチャを用意し、描画に使うGPUバッファを作ります。

## 次に読み込むとき

[ModelGeometryCache](../../Engine/Resources/Mesh/ModelGeometryCache.cpp) で元データと読み込み条件を確認します。条件が合えば、変換済みの形状やパーツの位置を復元します。キャッシュを読み込めない場合は元データから作り直します。

保存するのは形状やマテリアルの参照情報です。テクスチャはその都度探して読み込みます。
