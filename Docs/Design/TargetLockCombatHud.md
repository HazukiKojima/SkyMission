# 目標選択とHUDの更新

目標を切り替えたとき、画面上の枠とレーダーが同じ敵機を示すように、選択中の目標をゲーム側で一元管理しています。

1. [入力処理](../../Game/Combat/CombatController.h) がTabとゲームパッドのY／△の短押しを同じ操作にまとめます。
2. [TargetingSystem](../../Game/Combat/Targeting/TargetingSystem.cpp) が選択した機体を `ObjectId` で記録します。
3. [FlightScene](../../Game/Scene/FlightScene.cpp) が撃墜や増援を反映し、画面表示に必要な情報を `CombatSnapshot` にまとめます。
4. [CombatHudPresenter](../../Game/UI/CombatHudPresenter.cpp) が表示する枠や文字を決めます。[レーダー](RadarMap.md)も同じ情報を使います。

## 機体と目標枠のずれを防ぐ

ゲームの更新は60Hzです。描画時には機体の動きに合わせて目標位置も補間します。再挑戦時は直前のプレイの位置を引き継がないよう、描画履歴をリセットします。

[更新と描画の流れ](FlightSceneLifecycle.md) · [HUDの配置](VintageHud.md)
